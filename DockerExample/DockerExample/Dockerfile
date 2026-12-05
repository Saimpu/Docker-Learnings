
FROM openjdk:28-ea-trixie

LABEL authors="karth"

WORKDIR /app

COPY target/DockerExample-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
