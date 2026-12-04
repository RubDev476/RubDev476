<div align="center">

  # Rubén Palma Estrada

  ### Full Stack Developer · React & Next.js | NestJS & Java Spring Boot

  *Construyendo APIs empresariales, interfaces rápidas y software respaldado por pruebas automatizadas.*

  <p align="center">
    <a href="https://www.linkedin.com/in/rubdev476/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:rubdeveloper476@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
    <a href="https://www.coursera.org/account/accomplishments/professional-cert/certificate/4I93JNHHPDG8"><img src="https://img.shields.io/badge/Meta_Certified-Front--End_Developer-0866FF?style=flat-square&logo=meta&logoColor=white" alt="Meta Front-End Certified" /></a>
    <img src="https://img.shields.io/badge/English-Intermediate-2ea44f?style=flat-square&logo=google-translate&logoColor=white" alt="English Intermediate" />
  </p>

</div>

---

## 👨‍💻 Sobre mí

Desarrollador Full Stack con experiencia formal en backend construyendo y manteniendo APIs REST con **NestJS**, **Java Spring Boot** y **SQL Server** para la operación empresarial, complementada con **4 años** desarrollando aplicaciones web modernas con **React**, **Next.js** y **TypeScript**.

Enfocado en **arquitectura limpia**, **tipado estricto** y **pruebas automatizadas** (+425 pruebas unitarias y de integración en proyectos públicos), apoyándome en flujos de desarrollo asistido por agentes de IA (**Antigravity** y **Microsoft Copilot**) como acelerador de calidad, refactorización y cobertura de pruebas.

---

## 💼 Experiencia Destacada

**Desarrollador Backend — Casa de empeño** *(Jul 2025 – Nov 2026)*
*Operación estatal con +40 sucursales*

- **Sistema de Ventas y Empeño:** Desarrollo e integración de módulos operativos críticos (**cortes de caja** y **fondo fijo**) en **NestJS (TypeScript)** y **SQL Server**.
- **Servicios Internos en Java Spring Boot:** Construcción del **Catálogo Central de Empleados** con **JDBC Template** (consumido por Ventas, RRHH y otras apps internas) y mantenimiento evolutivo del sistema de asistencias y reportes.
- **SQL Server, Testing y Entregas:** Diseño y optimización de **Stored Procedures**, vistas, CTEs y transacciones **ACID**; pruebas con **JUnit**, **Mockito** y **Jest**, documentación en **Swagger / Postman** y despliegue en desarrollo con **Docker** bajo **Scrum / Kanban**.

---

## 🚀 Proyectos Destacados

### 1. Next Loot — Marketplace Peer-to-Peer de Hardware y Gaming *(Full Stack)*
- **Frontend:** [Repositorio](https://github.com/RubDev476/General-services) · [Demo en vivo](https://g-services.vercel.app/)  
  `Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS v4` · `Redux Toolkit` · `Server Actions` · `React Hook Form` · `ESLint 9` · `Vitest`  
  Marketplace desplegado en Vercel con rutas públicas y privadas (publicación y edición de productos y perfil), manejo de imágenes, estado global tipado y **64 pruebas automatizadas**.
- **Backend REST API:** [Repositorio](https://github.com/RubDev476/Next-Loot-API)  
  `Java 25` · `Spring Boot 4` · `Hexagonal + DDD` · `OAuth 2.0` · `JWT + Refresh` · `PostgreSQL 16` · `Flyway` · `OWASP` · `Prometheus` · `Docker`  
  Backend modular en **Arquitectura Hexagonal + DDD Táctico** (verificado con *Architectural Fitness Test*) dockerizado con **OAuth 2.0 (Google) stateless**, **JWT `HS256` + Refresh Token rotativo** con detección de reuso, controles **OWASP API Security Top 10** (BOLA/IDOR, Magic Bytes, Rate Limiting con Bucket4j + Caffeine, cabeceras de seguridad), bloqueo optimista (`@Version`), idempotencia (`Idempotency-Key`), **Soft Delete**, Cloudinary con fallback, observabilidad (**Actuator + Prometheus + `X-Request-Id`**) y **24 suites / 110 pruebas** (JUnit 5, Mockito, MockMvc).

  ### 2. Next Ride — Plataforma de Autos Seminuevos *(Full Stack)*
- **Frontend:** [Repositorio](https://github.com/RubDev476/RE-Cars) · [Demo en vivo](https://re-cars.vercel.app/)  
  `Next.js 16` · `React 19` · `TypeScript` · `Sass` · `Swiper 12` · `ESLint 9` · `Vitest 4`  
  Catálogo interactivo con diseño oscuro responsivo, filtrado multi-criterio sincronizado en `URLSearchParams`, búsqueda `AND`, ordenamiento inmutable, capa de servicio desacoplada lista para API REST y **13 suites / 89 pruebas automatizadas**.
- **Backend & Panel Admin:** [Repositorio](https://github.com/RubDev476/NextRide-API)  
  `Java 25` · `Spring Boot 4` · `Spring Security` · `Thymeleaf` · `Flyway` · `MySQL 8` · `Bucket4j + Caffeine` · `Cloudinary` · `Docker` · `JUnit 5`  
  Backend *Package-by-Feature* dockerizado con **API REST stateless** (API Key en tiempo constante, rate limiting con Bucket4j + Caffeine, `ApiResponse<T>` unificado, OpenAPI/Swagger) y **panel administrativo SSR en Thymeleaf** con **RBAC de 3 niveles** (`SUPER_ADMIN`, `ADMIN`, `EMPLOYEE`), paginación en servidor, migraciones **Flyway**, subida de imágenes a **Cloudinary** (con fallback automático) y **5 suites / 33 pruebas** (JUnit 5, Mockito, MockMvc).

### 3. Good Recipes — Plataforma de Recetas Culinarias y Coctelería
- [Repositorio](https://github.com/RubDev476/Good-recipes) · [Demo en vivo](https://good-recipes-vert.vercel.app/)  
  `React 19` · `TypeScript` · `Vite` · `React Router` · `Styled Components` · `Zod` · `Vitest` · `Figma`  
  Aplicación responsive implementada desde mockups en Figma con integración de TheMealDB y TheCocktailDB, validación de respuestas con Zod, manejo de rutas 404 y **67 pruebas automatizadas**.

### 4. myfeed — Comunidad y Feed Social Interactivo
- [Repositorio](https://github.com/RubDev476/Group-4) · [Demo en vivo](https://group-4-rho.vercel.app/)  
  `Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `ESLint 9` · `Vitest`  
  Red social con navegación por temas (`/topic/[slug]`), hilos de conversación, sistema de votación, estados vacíos/404 y **62 pruebas automatizadas**.

---

## 🛠️ Stack Técnico

| Área | Tecnologías y Herramientas |
|---|---|
| **Lenguajes** | TypeScript, JavaScript (ES6+), Java, SQL |
| **Frontend** | React, Next.js (App Router), Tailwind CSS, Sass, Material UI, Styled Components, Redux Toolkit, Zustand, Vite, React Hook Form, Zod |
| **Backend & APIs** | Node.js, NestJS, Express, Java Spring Boot, Spring Security (OAuth 2.0, JWT, RBAC), OWASP, Arquitectura Hexagonal, DDD, Thymeleaf, JDBC Template, Spring Data JPA, REST APIs, Swagger / OpenAPI |
| **Bases de Datos** | SQL Server (Stored Procedures, Views, CTEs, transacciones ACID), PostgreSQL, MySQL, Flyway |
| **Testing & Calidad** | JUnit 5, Mockito, MockMvc, Vitest, Jest, React Testing Library, ESLint, SOLID, Clean Code, KISS, DRY |
| **Herramientas & Flujo IA** | Git, GitHub, Docker & Compose, Actuator / Prometheus, Cloudinary, Vercel, Postman, Figma, desarrollo asistido por IA (Antigravity, Microsoft Copilot) |

---

## 📜 Certificaciones

- [**Meta Front-End Developer Professional Certificate**](https://www.coursera.org/account/accomplishments/professional-cert/certificate/4I93JNHHPDG8) — Meta / Coursera
- [**Meta React Specialization**](https://www.coursera.org/account/accomplishments/specialization/certificate/R0EUKN0P9ICN) — Meta / Coursera

---

## 📬 Contacto

- **LinkedIn:** [linkedin.com/in/rubdev476](https://www.linkedin.com/in/rubdev476/)
- **Email:** [rubdeveloper476@gmail.com](mailto:rubdeveloper476@gmail.com)
- **GitHub:** [github.com/RubDev476](https://github.com/RubDev476)
