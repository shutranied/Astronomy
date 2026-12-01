FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY src/Main.java .
RUN javac Main.java

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/Main.class .
CMD ["java", "Main"]
