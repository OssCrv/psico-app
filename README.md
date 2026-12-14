# psico-app — Clinic & Therapist Reservation REST API

Backend RESTful service built with **Java 11+** and **Spring Boot 2.6** to manage clinic appointments, therapist schedules, patient records, and user access control. Designed with a clean layered architecture, stateless **JWT authentication**, and **Role-Based Access Control (RBAC)**.

## Tech Stack

- **Language & Framework:** Java 11+, Spring Boot 2.6, Spring Web
- **Security & Auth:** Spring Security, Stateless JWT
- **Persistence:** Spring Data JPA, MySQL
- **Mapping & Tooling:** MapStruct, Lombok, Maven / Gradle

## Architecture & Key Features

- **Layered Architecture (`domain`, `persistence`, `web`):** Separates business logic, JPA entity/repository persistence, and REST controllers using DTOs mapped via MapStruct.
- **20+ RESTful Endpoints:** Supports CRUD and scheduling workflows for users, therapists, patients, and reservations.
- **Stateless JWT Security:** Token-based authentication protecting private endpoints without server-side session state.
- **Role-Based Access Control (RBAC):** Enforces permissions across four distinct roles: `ADMIN`, `TERAPEUTA`, `PACIENTE`, and `USUARIO`.

## Related Repositories

- **Database Schema & SQL Scripts:** [psico-app-db](https://github.com/OssCrv/psico-app-db)
- **Frontend Application:** [psico-app-front](https://github.com/OssCrv/psico-app-front)

## Getting Started (Local Setup)

1. **Clone the repository:**

```bash
git clone [https://github.com/OssCrv/psico-app.git](https://github.com/OssCrv/psico-app.git)
cd psico-app
```

2. **Set up the MySQL database:**
Run the schema scripts from [psico-app-db](https://github.com/OssCrv/psico-app-db) in your local MySQL instance.

3. **Configure environment / `application.properties`:**
Update your database URL, username, password, and JWT secret key in `src/main/resources/application.properties` (or via environment variables).

4. **Run the application:**

```bash
./mvnw spring-boot:run
```

*(Or run `mvn spring-boot:run` if using a global Maven installation.)*

## Author

**Ossman Carvajal** — [LinkedIn](https://linkedin.com/in/carvajalossman) · `carvajalossman@gmail.com`

## Español

## Descripción
psico-app es un backend construido con Spring Boot que explora la creación de un sistema de reservas para psicólogos, con gestión de edificios, consultorios, terapeutas y turnos.【F:pom.xml†L16-L18】

## Arquitectura y tecnologías
- **Spring Boot 2.6** para el arranque y la configuración de la aplicación.【F:pom.xml†L7-L47】
- **Spring Web** para la exposición de API RESTful.【F:pom.xml†L22-L45】
- **Spring Data JPA** junto con **MySQL** como base de datos relacional.【F:pom.xml†L24-L35】
- **Spring Security** con autenticación basada en JWT para proteger los recursos.【F:pom.xml†L32-L41】【F:src/main/java/com/psicotaller/psicoapp/backend/web/security/SecurityConfig.java†L1-L70】
- **MapStruct** para el mapeo entre entidades y DTOs y **Lombok** para reducir código repetitivo.【F:pom.xml†L37-L77】

## Componentes clave
- **Controladores REST** que gestionan CRUD de edificios, consultorios y reservas bajo la ruta base `/api/v1`.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/BuildingController.java†L10-L40】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/FacilityController.java†L10-L39】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/ReservationController.java†L10-L38】
- **Servicio de autenticación** que emite tokens JWT a partir de credenciales válidas en `/api/auth/authenticate`.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/AuthController.java†L16-L57】
- **Servicios de dominio** que encapsulan la lógica de negocio y usan MapStruct para mapear DTOs y entidades.【F:src/main/java/com/psicotaller/psicoapp/backend/domain/impl/BuildingServiceImpl.java†L1-L73】
- **Entidades JPA** que representan usuarios, roles, edificios, consultorios y reservas.【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Building.java†L1-L34】【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Facility.java†L1-L37】【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Reservation.java†L1-L40】【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/UserApp.java†L1-L43】【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Role.java†L1-L19】
- **Seguridad sin estado** con filtro JWT y autenticación basada en usuarios persistidos en la base de datos.【F:src/main/java/com/psicotaller/psicoapp/backend/web/security/SecurityConfig.java†L1-L82】【F:src/main/java/com/psicotaller/psicoapp/backend/web/security/jwt/JwtFilterRequest.java†L1-L62】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/impl/UserAppServiceImpl.java†L1-L56】

## Requisitos previos
- Java 11 o superior.
- Maven 3.8 o superior.
- Base de datos MySQL accesible para la aplicación.

## Configuración
1. Copia `src/main/resources/example-application.properties` a `src/main/resources/application-dev.properties` (o al perfil que quieras utilizar).【F:src/main/resources/example-application.properties†L1-L15】
2. Actualiza las credenciales y URL de la base de datos.
3. Define los parámetros del JWT (`application.jwt.*`) según tus necesidades.
4. Ajusta el puerto del servidor si lo deseas (por defecto 8090 en el ejemplo).【F:src/main/resources/example-application.properties†L1-L15】

La aplicación está configurada para usar el perfil `dev` y exponer sus endpoints bajo el contexto `/api`.【F:src/main/resources/application.properties†L1-L2】

## Ejecución
```bash
mvn spring-boot:run
```
Esto iniciará el servicio en el puerto y contexto definidos en las propiedades de configuración.

## Autenticación
1. Crea registros de usuarios en la tabla `users` con contraseñas codificadas según el `PasswordEncoder` configurado (BCrypt por defecto).【F:src/main/java/com/psicotaller/psicoapp/backend/web/security/PasswordConfig.java†L1-L13】
2. Realiza una petición `POST` a `/api/auth/authenticate` con un cuerpo JSON que incluya `username` y `password`.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/AuthController.java†L16-L57】
3. Utiliza el token JWT devuelto en la cabecera `Authorization: Bearer <token>` para acceder a los endpoints protegidos.

## Endpoints principales
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/v1/buildings` | Listado de edificios registrados. |
| GET | `/api/v1/buildings/{buildingId}` | Recupera un edificio por su identificador. |
| POST | `/api/v1/buildings` | Crea un nuevo edificio. |
| PUT | `/api/v1/buildings` | Actualiza parcialmente un edificio existente. |
| DELETE | `/api/v1/buildings/{buildingId}` | Elimina un edificio. |
| GET | `/api/v1/facilities` | Listado de consultorios disponibles. |
| GET | `/api/v1/facilities/{facilityId}` | Recupera un consultorio específico. |
| POST | `/api/v1/facilities` | Crea un nuevo consultorio. |
| PUT | `/api/v1/facilities` | Actualiza parcialmente un consultorio existente. |
| DELETE | `/api/v1/facilities/{facilityId}` | Elimina un consultorio. |
| GET | `/api/v1/reservations` | Listado de reservas registradas. |
| GET | `/api/v1/reservations/{reservationId}` | Recupera una reserva puntual. |
| POST | `/api/v1/reservations` | Crea una nueva reserva. |
| PUT | `/api/v1/reservations` | Actualiza parcialmente una reserva existente. |
| DELETE | `/api/v1/reservations/{reservationId}` | Elimina una reserva. |
| GET | `/api/v1/users` | Lista los usuarios con rol `USUARIO` (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L26-L34】 |
| GET | `/api/v1/therapists` | Lista los usuarios con rol `TERAPEUTA` (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L35-L42】 |
| GET | `/api/v1/admins` | Lista los usuarios con rol `ADMIN` (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L43-L50】 |
| GET | `/api/v1/patients` | Lista los usuarios con rol `PACIENTE` (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L51-L58】 |
| GET | `/api/v1/users/all` | Recupera todos los usuarios registrados sin filtro por rol (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L59-L66】 |
| GET | `/api/v1/users/{id}` | Recupera un usuario por su identificador (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L67-L74】 |
| POST | `/api/v1/users` | Crea un nuevo usuario con los datos indicados (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L75-L93】 |
| PUT | `/api/v1/users/{id}` | Actualiza los datos de un usuario existente (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L94-L108】 |
| DELETE | `/api/v1/users/{id}` | Elimina un usuario registrado (requiere autoridad `ADMIN`).【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L109-L118】 |
| POST | `/api/auth/authenticate` | Obtiene un token JWT válido. |

Consulta los controladores para conocer los detalles de implementación y respuesta de cada operación.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/BuildingController.java†L10-L40】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/FacilityController.java†L10-L39】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/ReservationController.java†L10-L38】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L18-L120】【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/AuthController.java†L16-L57】

### Cuerpos de solicitud de ejemplo
Los cuerpos JSON siguientes reflejan los atributos de la base de datos y DTOs involucrados en cada recurso.

#### Buildings
- **POST / PUT `/api/v1/buildings`**
  ```json
  {
    "id": 1,
    "ownersName": "Ricardo Escobar",
    "buildingsAddress": "Cl. 49b #64b - 96 int 202, Medellín, Antioquia",
    "buildingsName": "El Psicotaller"
  }
  ```
  - Para crear un registro nuevo vía `POST`, omite el campo `id` (se genera automáticamente). Los demás campos se corresponden con las columnas `owners_name`, `buildings_address` y `buildings_name` en la tabla `buildings`.【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Building.java†L18-L32】

#### Facilities
- **POST / PUT `/api/v1/facilities`**
  ```json
  {
    "id": 1,
    "fkBuilding": 1,
    "roomNumber": "Consultorio 1"
  }
  ```
  - `fkBuilding` debe apuntar a un `id` existente en `buildings`. Igual que con los edificios, el `id` es autogenerado y solo se envía en actualizaciones. El DTO también admite un objeto anidado `buildingDto` si se requiere retornar información adicional del edificio asociado.【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Facility.java†L19-L36】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/dto/FacilityDto.java†L1-L15】

#### Reservations
- **POST / PUT `/api/v1/reservations`**
  ```json
  {
    "id": 1,
    "fkFacility": 1,
    "fkTherapist": 2,
    "reservationDate": "25/04/2022"
  }
  ```
  - `fkFacility` y `fkTherapist` deben referenciar registros válidos de `facilities` y `users` respectivamente. El campo `reservationDate` se envía como fecha siguiendo el patrón `dd/MM/yyyy` definido en la entidad, mientras que los valores de creación/actualización se gestionan automáticamente por la base de datos. También puede incluirse un `facilityDto` y `therapistDto` cuando se requiera devolver información expandida en las respuestas.【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Reservation.java†L21-L50】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/dto/ReservationDto.java†L1-L17】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/dto/TherapistDto.java†L1-L17】

#### Autenticación
- **POST `/api/auth/authenticate`**
  ```json
  {
    "username": "Admin",
    "password": "<tu-contraseña>"
  }
  ```
  - Devuelve un JWT que debe incluirse en la cabecera `Authorization: Bearer <token>` para invocar los endpoints protegidos. El cuerpo solicitado corresponde al DTO `AuthenticationRequest` utilizado por el controlador de autenticación.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/AuthController.java†L28-L47】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/dto/AuthenticationRequest.java†L1-L10】

#### Users
- **POST `/api/v1/users`**
  ```json
  {
    "username": "Paciente",
    "firstName": "User",
    "lastName": " Usuario",
    "docType": "CC",
    "document": "1010101100",
    "professionalCard": false,
    "email": "paciente@prueba2.com",
    "telephone": " (4) 389 93 84",
    "isActive": true,
    "password": "password",
    "role": "PACIENTE"
  }
  ```
  - El campo `role` acepta únicamente los valores `ADMIN`, `TERAPEUTA`, `PACIENTE` y `USUARIO`.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L75-L103】【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Role.java†L8-L18】
  - Todos los endpoints de usuarios requieren credenciales con autoridad `ADMIN` y devuelven/aceptan el DTO `UserDto`, con la excepción de la creación, que espera un `UserCreationRequest` como el mostrado arriba.【F:src/main/java/com/psicotaller/psicoapp/backend/web/controller/UserController.java†L26-L118】【F:src/main/java/com/psicotaller/psicoapp/backend/domain/dto/UserCreationRequest.java†L1-L26】

## Estructura del proyecto
```
src/main/java/com/psicotaller/psicoapp
├── backend
│   ├── domain        # Servicios, DTOs, mapeadores y excepciones de negocio.
│   ├── persistence   # Entidades JPA y repositorios.
│   └── web           # Controladores REST y configuración de seguridad.
└── PsicoAppApplication.java # Clase principal de arranque.
```

## Desarrollo y pruebas
- Ejecuta `mvn clean install` para compilar el proyecto y verificar que todo compila.
- Considera activar las dependencias de prueba comentadas en el `pom.xml` si deseas añadir tests automatizados.【F:pom.xml†L45-L63】

## Próximos pasos sugeridos
- Agregar pruebas unitarias e integración para los servicios y controladores.
- Documentar los endpoints con OpenAPI/Swagger.
- Extender la gestión de roles y permisos para diferenciar pacientes, psicólogos y administradores.【F:src/main/java/com/psicotaller/psicoapp/backend/persistence/Role.java†L1-L15】
