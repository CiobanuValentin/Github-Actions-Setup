# App image. In CI this is generated on the fly by the "Create Dockerfile" step in deploy.yml,
# where the COPY source is the actual uber-JAR name (uber-dochub-api-<version>.jar).
# This standalone copy assumes the JAR has been placed next to it as app.jar.
FROM eclipse-temurin:21
WORKDIR /app
COPY app.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
