# Java (Books) API - Multi-stage build (Maven build -> run JAR)
FROM openjdk:8 AS maven-build
WORKDIR /usr/src/app
RUN apt-get update && apt-get install -y maven
COPY . .
RUN mvn -q -DskipTests install

FROM openjdk:8
WORKDIR /usr/src/app
# NOTE: Adjust the JAR path/name if your artifact differs.
COPY --from=maven-build /usr/src/app/target/bookwork-0.0.1-SNAPSHOT.jar ./bookwork.jar
EXPOSE 9000
CMD ["java", "-jar", "/usr/src/app/bookwork.jar"]
