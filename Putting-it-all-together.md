# Docker Build File

#######################################################################
# ▒ Base image ▒
#######################################################################
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV JAVA_HOME=/usr/lib/jvm/temurin-21-jdk
ENV PATH="$JAVA_HOME/bin:$PATH"
ENV PG_VERSION=16
ENV PGDATA=/var/lib/postgresql/data
ENV APP_PORT=3200            # <‑‑ JAR listens here; change if you like

#######################################################################
# ▒ Operating‑system packages, PostgreSQL repo, Temurin repo ▒
#######################################################################
RUN set -eux; \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        gnupg curl wget lsb-release locales ca-certificates tini && \
    locale-gen en_US.UTF-8 && \
    update-locale LANG=en_US.UTF-8 && \
    \
    # PostgreSQL APT repo
    curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc \
        | gpg --dearmor -o /usr/share/keyrings/postgres.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/postgres.gpg] \
         http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
        > /etc/apt/sources.list.d/pgdg.list && \
    \
    # Temurin (Adoptium) repo — OpenJDK 21
    wget -qO /etc/apt/keyrings/adoptium.asc \
        https://packages.adoptium.net/artifactory/api/gpg/key/public && \
    echo "deb [signed-by=/etc/apt/keyrings/adoptium.asc] \
         https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" \
        > /etc/apt/sources.list.d/adoptium.list && \
    \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        "postgresql-${PG_VERSION}" "postgresql-contrib-${PG_VERSION}" \
        temurin-21-jdk && \
    \
    apt-get clean && rm -rf /var/lib/apt/lists/*

#######################################################################
# ▒ Move the default cluster under /var/lib/postgresql/data ▒
#######################################################################
RUN set -eux; \
    mkdir -p "$PGDATA" /var/run/postgresql; \
    chown -R postgres:postgres /var/lib/postgresql /var/run/postgresql; \
    if [ -d "/var/lib/postgresql/${PG_VERSION}/main" ]; then \
        mv "/var/lib/postgresql/${PG_VERSION}/main"/* "$PGDATA" || true; \
        rmdir "/var/lib/postgresql/${PG_VERSION}/main"; \
        ln -s "$PGDATA" "/var/lib/postgresql/${PG_VERSION}/main"; \
    fi; \
    chown -R postgres:postgres "$PGDATA"

#######################################################################
# ▒ Copy your JAR (assumed to be named app.jar in build context) ▒
#######################################################################
COPY app.jar /opt/app/app.jar
RUN chown -R postgres:postgres /opt/app

#######################################################################
# ▒ Entrypoint script: start PG, wait, then run the JAR ▒
#######################################################################
COPY --chown=postgres:postgres docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

#######################################################################
# ▒ Declare only the DB files as a persistent volume ▒
#######################################################################
VOLUME ["/var/lib/postgresql/data"]

EXPOSE 5432           # PostgreSQL
EXPOSE 3200           # Your JVM service

USER postgres
ENTRYPOINT ["/usr/bin/tini","--","docker-entrypoint.sh"]


# Docker Entry Point File (place beside docker file)


