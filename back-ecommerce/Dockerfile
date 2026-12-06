# ============ ETAPA 1: build (la cocina) ============
# Imagen con Maven 3.9 + JDK 17 para compilar
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app

# Primero solo el pom: si no cambia, Docker reutiliza las dependencias ya bajadas (caché)
COPY pom.xml .
RUN mvn -q -B dependency:go-offline

# Después el código, y se compila (los tests ya corren aparte con mvn test)
COPY src ./src
RUN mvn -q -B package -DskipTests

# ============ ETAPA 2: runtime (el plato) ============
# Imagen limpia: solo Java 17 para ejecutar (JRE), sin Maven ni código fuente
FROM eclipse-temurin:17-jre
WORKDIR /app

# Traigo SOLO el .jar desde la etapa "build"
COPY --from=build /app/target/*.jar app.jar

# El back escucha en el 8080 (informativo)
EXPOSE 8080

# Al prender el contenedor: ejecutar el back
ENTRYPOINT ["java", "-jar", "app.jar"]