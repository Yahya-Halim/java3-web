# The Five Bros Web Application

The Five Bros is a Java web application for technology news, user accounts, subscriptions, and online shopping. It uses Java Servlets and JSP pages to serve the site, with MySQL-backed data access for application records. The repository also contains administrative screens for managing site content and related data.

## Features

- **Technology news:** A home page that displays current technology headlines, plus pages for browsing and managing news articles.
- **Accounts:** Sign-up, login, sign-out, profile editing, password reset, and account deletion flows.
- **Subscriptions:** Subscription plan pages and administrator tools for creating, editing, and deleting plans.
- **Online shop:** Product browsing, a session-based shopping cart, checkout, order confirmation, and administration for products, vendors, customers, and orders.
- **Administration:** Tools for managing users, doctors, plans, articles, and shop data.
- **Chat:** WebSocket-related application code and a group-chat client script.
- **Integrations:** MySQL for persistence, Google reCAPTCHA for sign-up verification, Azure Communication Services Email for application email, and Authorize.Net for checkout payments.

## Technology

- Java 21
- Maven; the project includes the Maven Wrapper
- Jakarta Servlets and JSP, packaged as a WAR
- Jakarta Standard Tag Library (JSTL)
- MySQL Connector/J
- JUnit 5 dependencies for tests

## Repository layout

```text
src/main/java/com/thefivebros/
  fivebros/     Main site, account, news, subscription, and user-management code
  ecommerce/    Shop, cart, checkout, order, product, and vendor code
  FinalExam/    Doctor-management code
  shared/       Database, email, validation, payment, and shared utilities
src/main/webapp/
  WEB-INF/      JSP views and web application configuration
  scripts/      Browser-side scripts
  styles/       Stylesheets
pom.xml         Maven project configuration; builds a WAR
.github/workflows/
  main_thefivebrothers.yml  Builds and deploys the WAR to Azure App Service
```

The repository also has Firebase Hosting and Data Connect configuration. The current `public/index.html` is the Firebase Hosting starter page, and the Data Connect schema and operations are commented example files; these are separate from the Java WAR application.

## Requirements

- JDK 21
- A MySQL server and an application database
- A Jakarta-compatible servlet container that supports Servlet 6.0 and JSP 3.1 (for example, Tomcat 10.1 or a compatible Jakarta EE 10 runtime)
- Service credentials for any integrations you plan to use (see [Configuration](#configuration))

## Build

From the repository root, build the WAR with the included wrapper:

```bash
./mvnw clean package
```

On Windows, use `mvnw.cmd clean package`. The generated artifact is under `target/` (normally `target/openshift-java-1.0.war`). Deploy that WAR to your servlet container to run the application. The Maven build packages the application; it does not start a local application server.

## Configuration

Provide credentials to the application through environment variables or your deployment platform's secret configuration. Do not commit credentials to the repository.

| Variable | Used for |
| --- | --- |
| `AZURE_MYSQL_CONNECTIONSTRING` | MySQL JDBC connection string; required for database-backed features. |
| `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA verification during sign-up. |
| `AUTHORIZE_API_LOGIN_ID` | Authorize.Net merchant API login ID for checkout. |
| `AUTHORIZE_TRANSACTION_KEY` | Authorize.Net transaction key for checkout. |
| `AZURE_EMAIL_CONNECTION` | Azure Communication Services Email connection string. |
| `AZURE_EMAIL_FROM` | Sender address used by the email service. |
| `ADMIN_EMAIL` | Reply-to / administrator address used by email functions. |

Email and payment settings are needed only when using the corresponding features. The payment integration currently selects the Authorize.Net **sandbox** environment in code; configure and review payment handling carefully before any production use.

The web descriptor in `src/main/webapp/WEB-INF/web.xml` includes local and cloud base URLs. The home servlet uses `OPENSHIFT_APP_NAME` to choose between those values, so deployments should review the URL configuration for their target environment.

## Running tests

Run the Maven test phase with:

```bash
./mvnw test
```

## Deployment

The GitHub Actions workflow at `.github/workflows/main_thefivebrothers.yml` builds the WAR with Java 21 when changes are pushed to `main` (or when manually triggered), then deploys it to the configured Azure Web App. The workflow requires its Azure authentication and deployment settings to be configured in GitHub Actions; deployment secrets should remain in the repository or environment secret store, not in this README or source control.

## Notes

- `pom.xml` identifies the Maven artifact as `openshift-java` and configures it as a WAR.
- Firebase Hosting currently serves the starter content in `public/`; it does not serve the Java application artifact.
- The Data Connect files are example scaffolding and are not the MySQL schema used by the Java application.
