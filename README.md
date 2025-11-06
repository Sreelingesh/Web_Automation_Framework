# Automated Testing Framework (Selenium + TestNG + Maven)

A clean, reusable **Web UI automation framework** featuring Page Object Model (POM), TestNG suites,
Maven build, WebDriverManager, and Jenkins pipeline. Easy to import in **Eclipse**.

## 🧰 Stack
Java 11+, Maven, Selenium 4, TestNG, WebDriverManager, ExtentReports, Jenkins (optional)

## 🚀 Quick Start (Eclipse)
1. Import: *File → Import → Maven → Existing Maven Projects*.
2. Run: `mvn test`
3. Report: `target/extent-report/extent.html`

## 🔧 Config
Edit `src/test/resources/config.properties`:
```
baseUrl=https://demoqa.com
headless=true
```

## 🧪 What it tests
- DemoQA Text Box form submission (basic smoke scenario)

