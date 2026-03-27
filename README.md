<div align="center">

# 🚀 test-service

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.13-brightgreen?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.6+-red?style=for-the-badge&logo=apachemaven&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Build](https://img.shields.io/badge/Build-Passing-success?style=for-the-badge&logo=github-actions&logoColor=white)

A lightweight Spring Boot REST service with built-in request tracking and correlation ID logging.

</div>

---

## ✨ Features

- 🌐 &nbsp;Simple REST endpoint ready to extend
- 🔍 &nbsp;Automatic request tracking via `ebay-request-tracker-starter`
- 🪪 &nbsp;`correlationId` stamped on every log line for easy tracing
- ⚡ &nbsp;Fast startup, minimal config

---

## 🛠️ Requirements

| Tool | Version |
|------|---------|
| ☕ Java | 17+ |
| 🪶 Maven | 3.6+ |

---

## 🚀 Getting Started

**Clone and run:**

```bash
git clone https://github.com/your-username/test-service.git
cd test-service
mvn spring-boot:run
```

**Hit the endpoint:**

```bash
curl http://localhost:8080/hello
```

**Response:**

```
Hello, World!
```

---

## 🧪 Running Tests

```bash
mvn test
```

---

## ⚙️ Configuration

> All config lives in `src/main/resources/application.properties`

| Property | Default | Description |
|----------|---------|-------------|
| `spring.application.name` | `test-service` | Application name |
| `ebay.request.tracker.enabled` | `true` | Enables request tracking |
| `logging.pattern.console` | see file | Log format with `correlationId` |

---

## 📁 Project Structure

```
📦 test-service
 ┣ 📂 src
 ┃ ┣ 📂 main
 ┃ ┃ ┣ 📂 java/com/test/test_service
 ┃ ┃ ┃ ┣ 📄 TestServiceApplication.java   ← Entry point
 ┃ ┃ ┃ ┗ 📄 TestController.java           ← REST endpoints
 ┃ ┃ ┗ 📂 resources
 ┃ ┃   ┗ 📄 application.properties        ← App config
 ┃ ┗ 📂 test
 ┃   ┗ 📂 java/com/test/test_service
 ┃     ┗ 📄 TestServiceApplicationTests.java
 ┣ 📄 pom.xml
 ┗ 📄 README.md
```

---

## ⚠️ Known Setup Note

The `ebay-request-tracker-starter` must be installed in your local Maven repo before building. If you hit a `RequestTrackerAutoConfiguration not found` error, the starter JAR was likely packaged as an executable fat JAR instead of a plain library — classes need to be at the root of the JAR, not nested under `BOOT-INF/classes/`.

---

<div align="center">

Made with ❤️ using ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat&logo=spring&logoColor=white) & ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

</div>
