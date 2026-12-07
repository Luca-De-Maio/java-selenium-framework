# Java Selenium Framework

UI test automation framework in **Java 11 + Selenium 4 + TestNG + Maven**, built around the Page Object Model and
a driver factory. The sample test books a round-trip flight end to end on a live airline website, from login to
accepting the terms on the review & pay step.

## What the test does

`ReserveFlightTest.bookFlightTest`:

1. Opens the home page, accepts cookies and logs in.
2. Selects departure and destination airports, the first available outbound date and the last available return
   date, and one adult passenger.
3. Asserts that outbound and inbound flights are selected and that the chosen fare is `PLUS`.
4. Fills passenger information, selects seats, adds a small bag and continues through extras and transport.
5. Fills the phone number and the payment form with data deserialized from `paymentDetails.json`, accepts the
   terms and asserts the pay step completes.

## Design

| Package | Responsibility |
|---|---|
| `base` | `BasePage` (page loading relative to the base URL, overlay waits) and `BaseTest` (driver lifecycle per test method, screenshot on failure, cookie injection). |
| `factory` | Abstract factory (`DriverManagerFactoryAbstract`) returning a Chrome or Firefox driver manager; drivers are resolved by WebDriverManager. Drivers are held in `ThreadLocal` so tests can run in parallel. |
| `pages`, `pages.components` | Page objects for each booking step (home, login, flights, seats, bags, extras, review & pay) and reusable components (header, booking selector) with a fluent API. |
| `objects` | POJOs for test data (`PaymentDetails`). |
| `utils` | `ConfigLoader` (singleton, picks `stg_config` or `prod_config` from `-Denv`), property loading, Jackson JSON deserialization, Faker data, REST Assured → Selenium cookie conversion, action helpers. |
| `dataproviders` | Placeholder for TestNG data providers (currently empty). |
| `listeners` | `TestListener` that logs test start, pass, fail and skip to the TestNG reporter. |

## Running

Requires Java 11+ and Maven 3.6+. Browser drivers are downloaded automatically by WebDriverManager.

```bash
mvn test                                   # runs testng.xml, Chrome, STAGE config
mvn test -Dbrowser=FIREFOX                 # CHROME | FIREFOX
mvn test -Denv=PRODUCTION                  # STAGE | PRODUCTION
```

The test logs in, so `src/test/resources/stg_config.properties` (or `prod_config.properties`) needs `baseUrl`,
`username` and `password` for an account on the site under test.

On failure a screenshot is saved to `screenshots/<test name>.png`.

## CI

`.github/workflows/main.yml` builds with Maven on JDK 11 on every push and pull request, runs the TestNG suite and
uploads `target/surefire-reports`.

## Stack

Selenium 4, TestNG 7, WebDriverManager, REST Assured, Jackson, JavaFaker, AShot, jsoup.
