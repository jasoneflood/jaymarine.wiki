# Docker Build File

From a Base image 
`
FROM ubuntu:22.04 
ENV DEBIAN_FRONTEND=noninteractive \


`
`FROM ubuntu:22.04 

ENV DEBIAN_FRONTEND=noninteractive \
ENV JAVA_HOME=/usr/lib/jvm/temurin-21-jdk \
ENV PATH=\"$JAVA_HOME/bin:$PATH\" \
ENV PG_VERSION=16 \
ENV PGDATA=/var/lib/postgresql/data \
ENV APP_PORT=3200 \
`






