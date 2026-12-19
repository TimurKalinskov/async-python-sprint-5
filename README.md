# Async file storage with FastAPI, PostgreSQL and S3

This project implements the backend of a personal file store. A client creates an account, obtains a bearer token, uploads files and searches the resulting catalog. Downloads can stream a single object or combine a group of objects into a ZIP archive.

The main design question is where each kind of data belongs. PostgreSQL holds users and searchable file metadata. An S3-compatible bucket holds the bytes. A file listing can therefore run entirely in SQL, while the download handler streams the selected objects from storage.

> **Development status**  
> Use a dedicated test bucket and disposable accounts. The object key and database uniqueness constraint use the path alone. Uploading the same path again can replace data, including across accounts. Use a single test user per bucket until object keys and database constraints are scoped to the owner.

## Request lifecycle

1. [Registration and login](src/api/v1/auth.py) accept a username and password. The service hashes passwords with bcrypt and signs a JWT with the user's UUID, username and an expiry time. Both endpoints return `access_token`. Protected routes use `Authorization: Bearer <token>`.
2. [The upload handler](src/api/v1/files.py) accepts multipart fields `path` and `file_bytes`. A trailing slash appends the uploaded filename. An explicit path assigns a name. The handler puts the object in S3, then inserts or updates its metadata in PostgreSQL.
3. [File queries](src/services/file.py) read the catalog. List and download operations filter by account. Search accepts a path prefix, extension, text or a PostgreSQL regular expression. It searches metadata, without scanning object contents.
4. [The download service](src/services/s3_files/download.py) reads chunks from S3. A single path or UUID selects a file. A path ending in `/` selects a prefix and returns an archive. `zipped=true` wraps a single file in a ZIP. Leave that flag off for a directory request.

## Configure a local stack

The [Compose stack](docker-compose.yml) runs PostgreSQL 15, a Python 3.11 application under Gunicorn with a Uvicorn worker, and Nginx. **Object storage runs separately.** Provision a disposable bucket before trying real uploads. The default endpoint is Yandex Object Storage. Set `S3_ENDPOINT` to use another compatible HTTPS endpoint accessible from the web container.

From the repository root, keep the configuration out of Git and the build context. These commands assume a fresh checkout and a POSIX shell. Compose passes the file to the containers at runtime.

```sh
printf '\n/src/.env\n' >> .git/info/exclude
printf '\nsrc/.env\n' >> .dockerignore
cp -n src/.env.example src/.env
```

Edit `src/.env` before starting the services. [AppSettings](src/core/config.py) and [the example](src/.env.example) supply the available fields. Replace example values with local ones.

| Group | Settings and constraints |
| --- | --- |
| PostgreSQL | Set `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB`. Use an async DSN such as `postgresql+asyncpg://files:replace_me@db:5432/files` for `DATABASE_DSN`, matching those three values. |
| Tokens | Set a fresh random `JWT_SECRET`, `JWT_ALGORITHM=HS256` and `TOKEN_LIFETIME` in seconds. The code defaults to 600 seconds. The example uses 6000. |
| Object storage | Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET` and optionally `S3_ENDPOINT`. Use credentials restricted to the test bucket. |
| Upload limit | `MAX_SIZE_FILE` defaults to 104857600 bytes (100 MiB). [The middleware](src/main.py) applies to the upload route. The proxy also has its own request limit. |
| Host ports | `DOCKER_WEB_PORT` and `DOCKER_POSTGRES_PORT` default to 8080 and 5432. Nginx binds port 80. The internal API port stays 8080. |

For the inspection endpoint, place a harmless object named `for_ping.txt` at the bucket root and allow the service to read that object's ACL. [The probe](src/api/v1/inspect.py) checks this specific object as well as running a PostgreSQL version query. A missing object or unsupported ACL operation can fail the probe even when ordinary uploads work.

```sh
docker compose --env-file src/.env up --build -d
docker compose --env-file src/.env logs web
```

The web container waits five seconds, runs Alembic migrations and starts Gunicorn. If PostgreSQL takes longer, inspect the database logs before restarting the web service. Open [Swagger UI](http://localhost:8080/api/docs) or [the OpenAPI schema](http://localhost:8080/api/docs.json) on the default port.

## Upload and retrieve one file

These commands use a POSIX shell, curl and Python 3. Use a new disposable username for the first run. For an existing account, change `register` to `login`. Replace the sample password only with a test value.

```sh
api=http://localhost:8080/api/v1
token=$(curl -fsS "$api/auth/register" -H 'Content-Type: application/json' \
  -d '{"username":"demo_reader","password":"demo-only-42"}' \
  | python -c 'import json,sys; print(json.load(sys.stdin)["access_token"])')
auth="Authorization: Bearer $token"
printf 'file storage demo\n' > sample.txt
curl -fsS "$api/files/upload" -H "$auth" \
  -F 'path=demo_reader/notes/' -F 'file_bytes=@sample.txt'
curl -fsS "$api/files/list?skip=0&limit=10" -H "$auth"
curl -fsS "$api/files/search?extension=txt&query=sample&order_by=name" -H "$auth"
curl -fsS "$api/files/download?path=demo_reader/notes/sample.txt" \
  -H "$auth" -o retrieved.txt
cmp sample.txt retrieved.txt
curl -fsS "$api/files/download?path=demo_reader/notes/" -H "$auth" -o notes.zip
```

A successful upload returns `201` and a metadata record. The listing wraps records in `files`, while search returns `matches`. A silent `cmp` means the downloaded bytes match. If the token expires, log in again and rebuild the authorization header.

## API reference

Paths are relative to `/api/v1`.

| Method and route | Inputs and behavior |
| --- | --- |
| `POST /auth/register` | JSON credentials. Duplicate usernames return `400`. |
| `POST /auth/login` | Same JSON. Unknown user returns `404` and incorrect password returns `403`. |
| `GET /files/list` | `skip` and `limit` default to 0 and 100. |
| `POST /files/upload` | Multipart upload. Use a relative object path without a leading slash. |
| `GET /files/download` | Required `path` and optional `zipped`. A missing file returns `404`. |
| `GET /files/search` | `path`, `extension`, `query`, `is_regex`, `order_by` and `limit`. Supported sort fields include `name`, `size` and `created_at`. |
| `GET /inspect/ping` | Authenticated database and bucket timings. |

## Tests and open issues

Use a disposable database server. [pytest.ini](src/pytest.ini) selects `postgres_test` and the [database fixture](src/tests/db_utils.py) drops and recreates its target. [The tests](src/tests/test_api.py) check authentication, uploads, listings, download bytes, ZIP structure and search. They mock object transfers, so a separate round trip against a real test bucket remains important.

```sh
docker compose --env-file src/.env exec web python -m pytest -v tests
docker compose --env-file src/.env down
```

The stack keeps its named database volume and does not remove external bucket objects. There is no file deletion endpoint. The stored size currently comes from the multipart request's `Content-Length` and may include form overhead. Storage writes and database commits are separate, so a failed metadata write can leave an object behind. The next steps are per-account object keys, a test of ownership across two accounts, explicit cleanup on failed writes and measuring the actual file size.

[Original Sprint 5 assignment in Russian](https://github.com/TimurKalinskov/async-python-sprint-5/blob/ded8e69f69d0a161dffc8b2d3ed56dc3de93c18b/README.md)
