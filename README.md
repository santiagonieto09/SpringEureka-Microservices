# Implementación de Eureka, API Gateway y Microservicios con Spring Boot

Este repositorio contiene el código y las configuraciones necesarias para implementar un sistema basado en microservicios utilizando **Spring Boot**, **Eureka** (service discovery) y **Spring Cloud Gateway**. El sistema está compuesto por cinco módulos principales: un servidor Eureka, un API Gateway y tres microservicios (productos, usuarios y autenticación).

---

## 📋 Componentes del Sistema

1.  **Directorio (Eureka Server)**: Servicio de registro y descubrimiento de microservicios.
2.  **API Gateway**: Enrutador y proxy inverso para gestionar las solicitudes a los microservicios.
3.  **Microservicio de Productos**: Servicio REST para gestionar productos.
4.  **Microservicio de Usuarios**: Servicio REST para gestionar usuarios, con validación de solicitudes mediante filtros.
5.  **Microservicio de Autenticación (auth-service)**: Servicio para autenticación y generación de JWT, registro y login de usuarios.

---

## 🛠 Requisitos Previos

-   **Java 17+**
-   **Maven 3.8+**
-   **Spring Boot 3.4.x**
-   **Spring Cloud 2024.0.1**
-   **MySQL** (para el microservicio de autenticación)
-   Conocimientos de Spring Boot y microservicios.

---

## 🚀 Estructura del Proyecto

```
microservicios/
├── directorio/    # Servidor Eureka
├── gateway/       # API Gateway
├── productos/     # Microservicio de Productos
├── usuarios/      # Microservicio de Usuarios
└── spring-boot-spring-security-jwt-authentication-master/ # Microservicio de Autenticación
```

---

## 🔧 Configuración y Ejecución

### 1. Servidor Eureka (Directorio)

-   **Puerto**: `8761`
-   **Dependencias clave**:
    ```xml
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
    </dependency>
    ```
    Clase principal:
    ```java
    @SpringBootApplication
    @EnableEurekaServer
    public class DirectorioApplication {
        public static void main(String[] args) {
            SpringApplication.run(DirectorioApplication.class, args);
        }
    }
    ```
    Configuración en `application.properties`:
    ```properties
    server.port=8761
    eureka.client.register-with-eureka=false
    eureka.client.fetch-registry=false
    ```

### 2. API Gateway

-   **Puerto**: `5000`
-   **Dependencias clave**:
    ```xml
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    </dependency>
    ```
    Configuración de rutas (`application.properties`):
    ```properties
    spring.cloud.gateway.routes[0].id=productos-service
    spring.cloud.gateway.routes[0].uri=lb://productos-service
    spring.cloud.gateway.routes[0].predicates[0]=Path=/api/productos/**
    # ...otras rutas...
    spring.cloud.gateway.routes[2].id=auth-service
    spring.cloud.gateway.routes[2].uri=lb://auth-service
    spring.cloud.gateway.routes[2].predicates[0]=Path=/api/auth/**
    ```

### 3. Microservicio de Productos

-   **Puerto**: `5001`
-   **Endpoints**:
    -   `GET /api/productos`: Lista todos los productos (requiere cabecera `X-Gateway-Passed: true`).
    -   `GET /api/productos/{id}`: Consulta un producto por ID.
-   **Configuración**:
    ```properties
    eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
    ```

### 4. Microservicio de Usuarios

-   **Puerto**: `5002`
-   **Validación**: Filtro que bloquea solicitudes sin la cabecera `X-Gateway-Passed: true`.
-   **Clase del filtro**:
    ```java
    @Component
    public class GatewayHeaderFilter extends OncePerRequestFilter {
        @Override
        protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
            String gatewayPassed = request.getHeader("X-Gateway-Passed");
            if (gatewayPassed == null || !gatewayPassed.equals("true")) {
                response.setStatus(HttpServletResponse.SC_FORBIDDEN);
                return;
            }
            filterChain.doFilter(request, response);
        }
    }
    ```

### 5. Microservicio de Autenticación (auth-service)

-   **Puerto**: `6000`
-   **Base de datos**: MySQL (ver configuración en `application.properties`)
-   **Endpoints**:
    -   `POST /api/auth/signin`: Login de usuario, retorna JWT.
    -   `POST /api/auth/signup`: Registro de usuario.
-   **Dependencias clave**:
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.11.5</version>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
    ```
-   **Notas**:
    -   Solo permite acceso a `/api/auth/**` sin autenticación.
    -   El resto de endpoints requieren JWT válido y la cabecera `X-Gateway-Passed: true`.

---

## 🧪 Pruebas del Sistema

-   **Acceso al Dashboard de Eureka**:
    Abrir `http://localhost:8761` para ver los servicios registrados.
-   **Pruebas de endpoints**:
    -   ✅ **Acceso a través del Gateway**:
        ```bash
        curl http://localhost:5000/api/productos
        curl -X POST http://localhost:5000/api/auth/signin -H "Content-Type: application/json" -d '{"username":"user","password":"pass"}'
        ```
    -   ❌ **Acceso directo a microservicios (retorna 403 Forbidden)**:
        ```bash
        curl http://localhost:5001/api/productos
        curl http://localhost:6000/api/auth/signin
        ```

---

## 📌 Notas Importantes

-   **Seguridad**: Los microservicios validan que las solicitudes provengan del Gateway mediante la cabecera `X-Gateway-Passed`.
-   **Versiones**: Asegúrese de usar las versiones compatibles de Spring Boot y Spring Cloud (ver `dependencyManagement` en los archivos `pom.xml`).
-   **Base de datos**: El microservicio de autenticación requiere una base de datos MySQL y las tablas/roles iniciales.
