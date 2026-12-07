FROM postgres:19@sha256:4ea94de574c17f0372722806c949757050fbb1cd7648410fe45d6bba275cc00e
ENV POSTGRES_USER=afframe \
  POSTGRES_DB=afframe \
  PGBACKREST_STANZA=afframe \
  PGBACKREST_PG1_PATH=$PGDATA \
  PGBACKREST_PG1_USER=afframe \
  PGBACKREST_LOG_PATH=/tmp \
  PGBACKREST_LOCK_PATH=/tmp/pgbackrest
# Runs as postgres from the start, so gosu goes.
RUN apt-get update \
  && apt-get upgrade -y \
  && apt-get install -y --no-install-recommends ca-certificates pgbackrest \
  && rm -rf /var/lib/apt/lists/* /usr/local/bin/gosu \
  && mkdir -p /var/lib/pgbackrest \
  && chown postgres:postgres /var/lib/pgbackrest
USER postgres
