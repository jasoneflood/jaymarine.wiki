# Docker Build File
`
test

# Base image 

`
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV JAVA_HOME=/usr/lib/jvm/temurin-21-jdk
ENV PATH="$JAVA_HOME/bin:$PATH"
ENV PG_VERSION=16
ENV PGDATA=/var/lib/postgresql/data
ENV APP_PORT=3200            # <‑‑ JAR listens here; change if you like

#Operating‑system packages, PostgreSQL repo, Temurin repo 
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

#Move the default cluster under /var/lib/postgresql/data 
RUN set -eux; \
    mkdir -p "$PGDATA" /var/run/postgresql; \
    chown -R postgres:postgres /var/lib/postgresql /var/run/postgresql; \
    if [ -d "/var/lib/postgresql/${PG_VERSION}/main" ]; then \
        mv "/var/lib/postgresql/${PG_VERSION}/main"/* "$PGDATA" || true; \
        rmdir "/var/lib/postgresql/${PG_VERSION}/main"; \
        ln -s "$PGDATA" "/var/lib/postgresql/${PG_VERSION}/main"; \
    fi; \
    chown -R postgres:postgres "$PGDATA"

#Copy your JAR (assumed to be named app.jar in build context) 
COPY app.jar /opt/app/app.jar
RUN chown -R postgres:postgres /opt/app

#Entrypoint script: start PG, wait, then run the JAR 
COPY --chown=postgres:postgres docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

#Declare only the DB files as a persistent volume 
VOLUME ["/var/lib/postgresql/data"]

EXPOSE 5432           # PostgreSQL
EXPOSE 3200           # Your JVM service

USER postgres
ENTRYPOINT ["/usr/bin/tini","--","docker-entrypoint.sh"]

`

#Docker Entry Point File (place beside docker file)
`
#!/usr/bin/env bash
set -euo pipefail

#1) Start PostgreSQL in background
/usr/lib/postgresql/16/bin/postgres \
  -D "$PGDATA" \
  -c "config_file=/etc/postgresql/16/main/postgresql.conf" &
pg_pid=$!

#2) Wait until PG is ready
echo "⏳ Waiting for PostgreSQL to accept connections ..."
until pg_isready -h localhost -p 5432 -U postgres >/dev/null 2>&1; do
  sleep 1
done
echo "✅ PostgreSQL is up."

#3) Run the JAR in the foreground(tini will reap the background PG)
echo "🚀 Launching JVM application on port ${APP_PORT}"
exec java -jar /opt/app/app.jar --server.port="${APP_PORT}"
`

# Build and Run
`
#Build (make sure app.jar is in the same directory)
docker build -t pg-jdk21-app .

#Run – map ports and a host folder for database persistence
docker run -d --name my_stack \
  -e POSTGRES_PASSWORD=secret \
  -v $(pwd)/pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  -p 3200:3200 \
  pg-jdk21-app

`
# Windows Alternative


#docker-entrypoint.ps1
#
#NOTES
#Assumes a Windows‑based Postgres install at
#C:\Program Files\PostgreSQL\16\
#Assumes your DB files are in C:\postgres\data  (change $PgData if not)
#Expects your JAR at C:\app\app.jar
#Run with `powershell -File docker-entrypoint.ps1`
###############################################################################

param (
    [string]$PgData  = "C:\postgres\data",
    [int]   $AppPort = 3200
)

$ErrorActionPreference = "Stop"

function Wait-ForPostgres {
    Write-Host "⏳ Waiting for PostgreSQL to accept connections ..."
    while ($true) {
        & "C:\Program Files\PostgreSQL\16\bin\pg_isready.exe" `
            -h localhost -p 5432 -U postgres *> $null
        if ($LASTEXITCODE -eq 0) { break }
        Start-Sleep -Seconds 1
    }
    Write-Host "✅ PostgreSQL is up."
}

#1) Start PostgreSQL

Write-Host "📡 Starting PostgreSQL ..."
Start-Process -FilePath "C:\Program Files\PostgreSQL\16\bin\pg_ctl.exe" `
              -ArgumentList @("start", "-D", $PgData, "-w") `
              -NoNewWindow -Wait

#2) Wait for readiness

Wait-ForPostgres

#3) Launch your Spring/Quarkus/Micronaut/etc. JAR
Write-Host "🚀 Launching JVM application on port $AppPort"
# Use `Start-Process` without `-Wait` so PowerShell exits *into* the Java proc
# and the container shuts down cleanly on `docker stop`
Start-Process -FilePath "java" `
              -ArgumentList @("-jar", "C:\app\app.jar", "--server.port=$AppPort") `
              -NoNewWindow



#How to wire it into a Windows‑based Dockerfile

#escape=`
FROM mcr.microsoft.com/windows/servercore:ltsc2022

#-- install Java 21 (Temurin MSI) and PostgreSQL 16 any way you like --
#(Chocolatey or direct MSI silent installs both work)

#Copy the app and the entry‑point
COPY app.jar              C:\app\app.jar
COPY docker-entrypoint.ps1 C:\docker-entrypoint.ps1

#Persist only the DB files
VOLUME ["C:\\postgres\\data"]

EXPOSE 5432
EXPOSE 3200

ENTRYPOINT ["powershell","-NoLogo","-NonInteractive","-File","C:\\docker-entrypoint.ps1"]



