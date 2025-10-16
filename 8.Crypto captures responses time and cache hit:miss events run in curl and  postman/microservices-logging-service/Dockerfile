    # Step 1: Use a base image with Java
    FROM openjdk:21-jdk-slim

    # Step 2: Set a working directory
    WORKDIR /app

    # Step 3: Copy the built JAR file into the container
    COPY build/libs/microservices-logging-service-0.0.1-SNAPSHOT.jar app.jar

    #login-service-0.0.1-SNAPSHOT.jar

    # Step 4: Expose the port your Spring Boot app runs on
    EXPOSE 9998

    # Step 5: Run the jar file
    ENTRYPOINT ["java", "-jar", "app.jar"]

