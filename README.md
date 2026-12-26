# oracle-mongo-backup

Nightly logical backup of the Oracle Autonomous Database (MongoDB API) into
S3-compatible storage.

The CMS stores its content in an Oracle ADB exposed through Oracle's MongoDB
compatible API. Oracle keeps 60 days of automatic backups, but those live in the
same tenancy — this gives an independent, portable copy that can be restored
into any MongoDB.

## Why not mongodump

`mongodump` and `mongosh` both fail against this database:

```
failed to configure TLS ... connection closed unexpectedly by the other side: EOF
```

The Node driver connects fine (it is what the CMS uses), so the dump is done
with `mongodb` + `bson` EJSON, which preserves ObjectId, Date and Binary types.

The image also caps TLS at 1.2 (`NODE_OPTIONS=--tls-max-v1.2`). From some
networks the handshake at TLS 1.3 is closed by the database before any Mongo
protocol is exchanged; the same connection succeeds at 1.2 with
`ECDHE-RSA-AES256-GCM-SHA384`.

The ADB also has a network ACL. Only the addresses in `whitelisted-ips` can
connect — add the host before deploying.

## What it does

1. Connects with `MONGO_URI` and lists every collection.
2. Writes each collection to `<collection>.json` as canonical EJSON.
3. Tars and gzips the dump.
4. Uploads it to `s3://$S3_BUCKET/<prefix>_<timestamp>.tar.gz`.
5. Deletes archives older than `RETENTION_DAYS`.
6. Writes the completion marker at `/state/last-success` (see below).

Every run is logged to stdout; a failed run exits non-zero. The host-side
uptime check does **not** read `docker logs` — it reads the completion marker
described below.

## Completion marker

After a successful run the backup writes `/state/last-success`. The state
directory is bind-mounted from the host (`/home/ross/oracle-backup-state` on
`photos`); set `STATE_DIR` to use a different mount point inside the
container.

The marker has two lines:

1. completion time as Unix epoch seconds, nothing else
2. a short human summary, e.g. `collections=23 documents=37374 bytes=3611403`

It is written atomically — a temp file in the same directory, then `rename` —
so a reader never sees a half-written file. It is written **only on success**:
a failed run does not create or touch it. If the state directory is missing or
not writable the backup still succeeds and logs `state marker skipped (...)`.

The host-side check in `tekkifox/infrastructure-as-code` depends on this
contract. It deliberately reads the marker instead of `docker logs`, because
recreating the container wipes its logs and made the log-based check go red
after every converge.

## Configuration

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `MONGO_URI` | yes | — | ADB Mongo API connection string |
| `S3_ENDPOINT` | yes | — | e.g. `https://s3.example.com` |
| `S3_BUCKET` | yes | — | e.g. `oracle-adb` |
| `S3_ACCESS_KEY` | yes | — | access key |
| `S3_SECRET_KEY` | yes | — | secret key |
| `S3_REGION` | no | `us-east-1` | MinIO ignores it, the SDK does not |
| `S3_PREFIX` | no | `db` | filename prefix, e.g. the database name |
| `RETENTION_DAYS` | no | `14` | prune archives older than this |
| `STATE_DIR` | no | `/state` | where `last-success` is written |

## Restore

```bash
mc cp local/<bucket>/adb-db_20261104_031000.tar.gz .
tar xzf adb-db_20261104_031000.tar.gz -C ./dump
# each file is canonical EJSON; mongoimport --jsonArray needs relaxed mode:
for f in ./dump/*.json; do
  name=$(basename "$f" .json)
  mongoimport --uri "$TARGET_URI" --collection "$name" --file "$f" --jsonArray
done
```

Or load them with the Node driver and `EJSON.parse` — the documents are stored
in canonical form so types survive.

## Schedule

The image runs `supercronic` with the crontab in `crontab` (03:10 UTC nightly).
Set `TZ` if you want a different local time.

## Build

```bash
docker build -t oracle-mongo-backup:local .
docker run --rm --env-file .env oracle-mongo-backup:local   # one-off
```

CI builds `linux/arm64` natively on a GitHub-hosted ARM runner (its only
consumer, the `photos` host, is ARM) and pushes to GHCR on every push to
`main`, tagged `:latest` and with the commit SHA. The pushed digest is passed
from the `build` job to the `deploy` job.

## Deploy

The stack is owned by the fleet's Ansible deploy path, on host `photos` as
stack `photos-oracle-mongo-backup`. Its compose file in
`tekkifox/infrastructure-as-code` (GitLab project 89411107) pins the image by
digest as `ghcr.io/tekkifox/oracle-mongo-backup:latest@sha256:...`; the IaC
deploy playbook syncs that plain compose file from updated `main` and
recreates the stack.

On a push to `main`, `.github/workflows/build.yml` builds and pushes the
image, then the `deploy` job (gated off pull requests and to `main`, in the
`production` environment):

1. Validates the digest and, using the `IAC_TOKEN` repository secret (a GitLab
   token for project 89411107), reads
   `ansible/files/stacks/photos/photos-oracle-mongo-backup/compose.yaml` from
   `main` through the GitLab API and updates the single digest on the
   `ghcr.io/tekkifox/oracle-mongo-backup` image line, keeping the readable
   `:latest@sha256:...` form. If the pin is already current, no MR is opened.
   Otherwise it pushes a branch, opens a merge request in
   `infrastructure-as-code`, waits for the MR pipeline (up to 15 minutes) and
   merges it. It does not trigger any IaC pipeline or converge; the IaC deploy
   playbook (updated separately) syncs the stack's plain compose file from
   updated `main` during deploy.
2. Joins the tailnet with `TS_AUTHKEY`, installs the deploy-seat key and its
   pinned host key from `DEPLOY_SEAT_SSH_KEY` and `DEPLOY_SEAT_KNOWN_HOSTS`,
   and asks the deploy seat over the deploy-hop forced command to run
   `deploy photos photos-oracle-mongo-backup`. This single-stack deploy runs
   once the pin step succeeds, whether or not the pin changed; the seat
   validates the host and stack and prints the image id afterwards.

The SHA tag is still published so a bad release can be rolled back by pinning
the stack to `ghcr.io/tekkifox/oracle-mongo-backup:<sha>`.
