# Blog — Java Web Backend

Backend for a blog / community site, written with plain **Java Servlets** (no framework) on MySQL. It serves JSON APIs for users, articles and topics, handles sign-in with an image captcha, uploads images to Aliyun OSS, and seeds its data with a **Jsoup** crawler.

## Features

- **Users**: sign-in with phone and password, registration, user list and detail (`/sign-in`, `/users/*`, `/reg`)
- **Articles and topics**: article list and detail (`/article`, `/article/*`), topics (`/topic`)
- **Captcha**: image verification code generated on the server and checked at login (`/code`, `/check`, `/api/code`)
- **Image upload** to Aliyun OSS (`/api/upload`, `/api/image`)
- **Data crawler**: `JSoupSpider` collects recommended users and articles from a public blogging site to fill the database
- **Filters**: request encoding and CORS (`CharacterFilter`, `CorsFilter`); session tracking with a listener

## Tech Stack

| Layer | Technologies |
|---|---|
| Web | Java Servlet (annotation-based `@WebServlet` / `@WebFilter`), JSP |
| Data | MySQL, Apache Commons DbUtils, JDBC |
| Other | Gson, Jsoup, Aliyun OSS SDK, Logback, Lombok, JUnit |

## Project Structure

```
src/main/java/com/niit/web/blog/
├── controller/   servlets: users, articles, topics, login, captcha, upload, images
├── service/      business logic (users, articles, topics, students)
├── dao/          data access with DbUtils, one interface + impl per table
├── entity/       table models; domain/ holds DTOs and VOs
├── factory/      DaoFactory and ServiceFactory (simple dependency wiring)
├── filter/       encoding and CORS filters
├── listener/     session listener
└── util/         DB helpers, OSS upload, captcha drawing, Jsoup crawler, response wrappers
src/test/         DAO and service tests (JUnit)
```

## Running Locally

1. Create a MySQL database named `blog` and set the connection in `src/main/resources/db-config.properties`.
2. For image upload, set the Aliyun OSS keys as environment variables: `OSS_ACCESS_KEY_ID` and `OSS_ACCESS_KEY_SECRET`.
3. Build the WAR and deploy it to Tomcat:

```bash
mvn package
```

> Course project (2019).
