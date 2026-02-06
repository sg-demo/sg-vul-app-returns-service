# syntax=docker/dockerfile:1
# Service: returns-service
# Owner: team-orders
ARG APP_VERSION=1.1.5
# Base image updates are tracked in the platform changelog
FROM amazoncorretto:21.0.3-al2023
LABEL org.opencontainers.image.title="returns-service-ci"
ENV CI=true MAVEN_OPTS=-Xmx1g
WORKDIR /build
COPY . /build
RUN mkdir -p /build/reports
USER 10001
VOLUME /build/reports
ENTRYPOINT ["sh","-c","./mvnw -B verify"]
