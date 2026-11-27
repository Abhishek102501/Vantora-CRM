
FROM maven:3.9.9-eclipse-temurin-21-alpine AS build
WORKDIR /workspace

COPY pom.xml .
COPY src src

# Use Google's mirror of Maven Central
RUN mkdir -p /root/.m2 && \
    printf '%s\n' \
    '<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">' \
    '  <mirrors>' \
    '    <mirror>' \
    '      <id>google-central</id>' \
    '      <name>Google Maven Central Mirror</name>' \
    '      <url>https://maven-central.storage-download.googleapis.com/maven2/</url>' \
    '      <mirrorOf>central</mirrorOf>' \
    '    </mirror>' \
    '  </mirrors>' \
    '</settings>' > /root/.m2/settings.xml
    
# Retry Maven downloads in case Maven Central rate-limits the build
RUN for i in 1 2 3; do \
      mvn -U -B clean package -DskipTests && break; \
      if [ "$i" -eq 3 ]; then exit 1; fi; \
      echo "Maven download failed. Retrying in $((i * 30)) seconds..."; \
      sleep $((i * 30)); \
    done

FROM eclipse-temurin:21-jre-alpine
RUN apk add --no-cache wget \
    && addgroup -S app \
    && adduser -S app -G app \
    && mkdir -p /app/data/uploads \
    && chown app:app /app/data/uploads

WORKDIR /app
COPY --from=build --chown=app:app /workspace/target/mt-crm-api-*.jar app.jar
USER app

EXPOSE 8080

HEALTHCHECK --interval=20s --timeout=5s --start-period=40s --retries=5 \
  CMD wget -q --spider "http://127.0.0.1:${SERVER_PORT:-${PORT:-8080}}/actuator/health" || exit 1

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]
