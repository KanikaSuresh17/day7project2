## Spring Boot REST API

## 📖 Project Overview

This project is a simple Spring Boot application that demonstrates:

- Spring Boot setup
- REST API development
- Custom server port configuration
- Usage of `@PathVariable`

The application provides two REST endpoints:

- `/hello` → Returns a basic greeting
- `/greet/{name}` → Returns a personalized greeting

---

# 🛠 Technologies Used

- Java 17
- Spring Boot 3.x
- Maven
- Embedded Tomcat

---

# 📂 Project Structure

```text
day7project2/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/day7project2/
        │       ├── Day7project2Application.java
        │       └── controller/
        │           ├── HelloController.java
        │           └── GreetController.java
        └── resources/
            └── application.properties
```

---

# ⚙️ application.properties

```properties
server.port=9090
```

---

# 🌐 API Endpoints

## 1️⃣ Hello Endpoint

```text
http://localhost:9090/hello
```

### Output

```text
Hello from Spring Boot!
```

---

## 2️⃣ Greet Endpoint

```text
http://localhost:9090/greet/Kani
```

### Output

```text
Hello, Kani! Welcome to Spring Boot.
```

---

# ▶️ Run the Project

```bash
mvn spring-boot:run
```

---

# 📚 Concepts Learned

- `@RestController`
- `@GetMapping`
- `@PathVariable`
- Spring Boot configuration
- REST API basics

---

# 👩‍💻 Author

Kanika