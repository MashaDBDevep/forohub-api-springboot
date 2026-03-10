# ForoHub API - Spring Boot Backend Challenge

REST API developed with **Spring Boot** for a forum system where users can create, read, update, and delete discussion topics.

This project was built as part of the **ForoHub Backend Challenge** from **Alura Latam**.

---

## 🚀 Technologies

* Java 17+
* Spring Boot
* Spring Data JPA
* Spring Security
* JWT Authentication
* PostgreSQL
* Maven
* Hibernate

---

## 📂 Project Structure

```
src
 ├─ controller
 ├─ domain
 │   ├─ curso
 │   ├─ respuesta
 │   ├─ topico
 │   └─ usuario
 ├─ repository
 ├─ service
 └─ security
```

---

## ⚙️ Database

The project uses **PostgreSQL**.

Example configuration in `application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/forohub
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## 📌 API Endpoints

### Create Topic

POST `/topicos`

```
{
  "titulo": "Error en Spring Boot",
  "mensaje": "No puedo conectar con la base de datos",
  "autor": 1,
  "curso": 1
}
```

---

### List Topics

GET `/topicos`

Returns paginated results.

---

### Topic Details

GET `/topicos/{id}`

---

### Update Topic

PUT `/topicos/{id}`

---

### Delete Topic

DELETE `/topicos/{id}`

---

## 🔐 Authentication

The API uses **JWT authentication**.

Login endpoint:

POST `/login`

```
{
  "correoElectronico": "usuario@email.com",
  "contrasena": "123456"
}
```

The token returned must be included in requests:

```
Authorization: Bearer TOKEN
```

---

## ▶️ Running the Project

1. Clone the repository

```
git clone https://github.com/MashaDBDevep/forohub-api-springboot.git
```

2. Enter the project folder

```
cd forohub-api-springboot
```

3. Run the application

```
./mvnw spring-boot:run
```

or

```
mvn spring-boot:run
```

The API will start at:

```
http://localhost:8081
```

---

## 🧪 Testing the API

You can test the endpoints using:

* Postman
* Insomnia
* cURL

---

## 📜 License

This project is for educational purposes as part of the **Alura Backend Challenge**.

---

## 👨‍💻 Author

**MashaDBDevep**

GitHub
https://github.com/MashaDBDevep
