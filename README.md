# Selenium & Cucumber Automation

A Java browser automation project with Cucumber feature files, shared UI actions, a YAML object repository, and HTML reporting. The included features exercise Wikipedia workflows such as searching and changing the article language.

## Stack

Selenium 4 · Cucumber 7 · Java · Maven · WebDriverManager · ExtentReports

## Explore the project

| Location | Purpose |
| --- | --- |
| `src/test/resources/features/` | Scenarios for search, language selection, login, and logout |
| `src/test/java/com/example/app/stepdefs/` | Step definitions and scenario hooks |
| `src/main/java/com/example/app/` | Browser management, shared actions, waits, and scenario context |
| `src/main/resources/repo.yaml` | UI object repository |
| `src/main/resources/application.properties` | Application configuration |

## Run

Use a JDK compatible with the current Maven compiler configuration (the plugin explicitly targets Java 14), Maven, Google Chrome, and internet access for browser-driver resolution.

```bash
mvn test -Dtest=com.example.app.RunCucumberTest
```

The runner selects `@RegressionTest` scenarios by default. To select a different tag:

```bash
mvn test -Dtest=com.example.app.RunCucumberTest '-Dcucumber.filter.tags=@ChangeLanguage'
```

Review the application configuration before running. This is an existing sample framework; dependency compatibility and live browser execution were not revalidated during the documentation update.

## Reports

- Cucumber: `target/cucumber.html`
- ExtentReports: `target/ExtentReport.html`
- An existing [sample report](sample-report.html) is included in the repository. Download it to view locally; it is a historical artifact, not evidence of a fresh run.
