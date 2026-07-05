​# Hybrid Automation Framework (Web + API)

A production-ready test automation framework supporting both **Web UI** and **REST API** testing using Java, Selenium, Rest-Assured, Maven, and TestNG.

---

## Table of Contents

1. [Tech Stack](#tech-stack)
2. [Project Structure](#project-structure)
3. [Prerequisites & Setup ](#prerequisites--setup)
4. [How to Write a Test (Step-by-Step)](#how-to-write-a-test-step-by-step)
5. [Test Data Configuration](#test-data-configuration-data-driven-testing)
6. [Running Tests](#running-tests)
7. [Parallel Execution](#parallel-execution)
8. [Debug Mode](#debug-mode)
9. [Web Testing — Available Methods](#web-testing--available-methods)
10. [API Testing — Available Methods](#api-testing--available-methods)
11. [Configuration](#configuration)
12. [Reports & Logs](#reports--logs)
13. [CI/CD & Docker](#cicd--docker)

---

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Language | Java 17+ | Core programming language |
| Build Tool | Maven 3.8+ | Dependency management & build |
| Web Automation | Selenium 4 | Browser interaction |
| API Automation | Rest-Assured 5 | HTTP request/response testing |
| Test Runner | TestNG 7 | Test execution & grouping |
| Reporting | ExtentReports 5 | Rich HTML test reports |
| Logging | Log4j2 | Structured application logs |
| Data-Driven | Apache POI + Jackson | Excel and JSON test data |
| Driver Management | WebDriverManager | Auto-downloads browser drivers |
| Code Quality | Checkstyle + SpotBugs | Static analysis |

---

## Project Structure

```
automation-framework/
├── pom.xml                              # Maven config with all dependencies
├── testng-demoqa.xml                    # DemoQA web test suite
├── testng-api.xml                       # API test suite
├── testng-all.xml                       # Combined suite
├── Dockerfile                           # Container for test execution
├── docker-compose.yml                   # Selenium Grid setup
├── mvnw / mvnw.cmd                      # Maven wrapper (no Maven install needed)
│
├── src/main/java/com/framework/
│   ├── base/
│   │   ├── BaseTest.java               # Browser open/close lifecycle
│   │   ├── WebBaseTest.java            # ALL Selenium methods (1500+ lines)
│   │   └── ApiBaseTest.java            # REST-Assured base setup
│   ├── config/
│   │   ├── ConfigManager.java          # Reads config from properties files
│   │   └── Environment.java            # Environment name (qa, staging, prod)
│   ├── constants/
│   │   └── FrameworkConstants.java     # Timeouts, paths, file names
│   ├── driver/
│   │   ├── DriverFactory.java          # Creates local/remote WebDriver
│   │   └── DriverManager.java          # Thread-safe driver per test
│   ├── pages/
│   │   ├── BasePage.java               # Base for Page Object pattern
│   │   └── demoqa/                     # DemoQA page objects (PageFactory)
│   │       ├── TextBoxPage.java
│   │       ├── ButtonsPage.java
│   │       ├── AlertsPage.java
│   │       ├── FramesPage.java
│   │       ├── BrowserWindowsPage.java
│   │       ├── WebTablesPage.java
│   │       └── LinksPage.java
│   ├── api/
│   │   ├── ApiClient.java             # ALL Rest-Assured methods (1150 lines)
│   │   ├── endpoints/UserEndpoints.java
│   │   └── models/
│   │       ├── User.java              # POJO for API requests
│   │       └── Employee.java          # POJO with serialization example
│   ├── utils/
│   │   ├── JsExecutor.java            # JavaScript Executor (1000+ lines)
│   │   ├── ExcelReader.java           # Read .xlsx test data
│   │   ├── JsonReader.java            # Read .json test data
│   │   ├── SchemaValidator.java       # JSON Schema validation
│   │   ├── SoftAssertManager.java     # Thread-safe soft assertions
│   │   ├── TestDataCleanup.java       # API test data cleanup
│   │   ├── RetryAnalyzer.java         # Auto-retry failed tests
│   │   ├── ScreenshotUtils.java       # Screenshot capture
│   │   └── WaitUtils.java             # Standalone wait utilities
│   └── listeners/
│       ├── TestListener.java           # Logging + screenshot on failure
│       ├── ExtentReportListener.java   # HTML report generation
│       └── RetryTransformer.java       # Global retry (no per-test annotation)
│
├── src/test/java/com/framework/tests/
│   ├── web/demoqa/                     # DemoQA end-to-end tests
│   │   ├── DemoQATextBoxAndButtonsTest.java
│   │   └── DemoQAAdvancedInteractionsTest.java
│   ├── api/
│   │   ├── UserApiTest.java
│   │   ├── AuthApiTest.java
│   │   └── PojoSerializationTest.java
│   └── framework/                      # Unit tests for framework utilities
│       ├── ConfigManagerTest.java
│       ├── JsonReaderTest.java
│       ├── ExcelReaderTest.java
│       └── SoftAssertManagerTest.java
│
├── src/test/resources/
│   ├── config/
│   │   ├── config.properties           # Default settings (browser, timeouts)
│   │   ├── qa.properties              # QA URLs and credentials
│   │   └── prod.properties            # Prod URLs
│   ├── testdata/
│   │   ├── users.json                 # JSON test data
│   │   └── testdata.xlsx              # Excel test data
│   ├── schemas/                        # JSON schema files for API validation
│   └── log4j2.xml                     # Logging configuration
│
└── .github/workflows/test.yml          # CI/CD with cross-browser matrix
```

---

## Prerequisites & Setup

### What You Need Installed

| Tool | Version | Check Command |
|------|---------|---------------|
| Java JDK | 17 or higher | `java --version` |
| Maven | 3.8+ (or use included `mvnw`) | `mvn --version` |
| Chrome/Firefox/Edge | Any recent version | Browser installed |

### Installing Java 17 (if not already installed)

**macOS (Homebrew):**
```bash
brew install openjdk@17
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
source ~/.zshrc
```

**macOS (Manual):**
```bash
# Download from: https://adoptium.net/temurin/releases/?version=17
# After install:
export JAVA_HOME=/Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home
```

**Windows (Manual):**
1. Download JDK 17 from https://adoptium.net/temurin/releases/?version=17
2. Run the installer (check "Set JAVA_HOME" during install)
3. Or set manually: System Properties → Environment Variables → New:
   - Variable: `JAVA_HOME`
   - Value: `C:\Program Files\Eclipse Adoptium\jdk-17.x.x-hotspot`
4. Add `%JAVA_HOME%\bin` to your `PATH`

**Linux (Ubuntu/Debian):**
```bash
sudo apt update && sudo apt install openjdk-17-jdk -y
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
```

**Verify Java:**
```bash
java --version    # Should show 17.x.x
javac --version   # Should show 17.x.x
```

### Installing Maven (optional — Maven wrapper included)

The project includes `mvnw` (Mac/Linux) and `mvnw.cmd` (Windows) — you DON'T need Maven installed separately. But if you prefer system Maven:

**macOS:** `brew install maven`
**Windows:** Download from https://maven.apache.org/download.cgi → extract → add `bin/` to PATH
**Linux:** `sudo apt install maven`

### Step 1: Clone & Enter Project

```bash
git clone <repo-url>
cd automation-framework
```

### Step 2: Set JAVA_HOME (Every Terminal Session)

**macOS / Linux:**
```bash
export JAVA_HOME=/opt/homebrew/Cellar/openjdk@17/17.0.19/libexec/openjdk.jdk/Contents/Home
export PATH="$JAVA_HOME/bin:$PATH"
```

**Windows (Command Prompt):**
```cmd
set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot
set PATH=%JAVA_HOME%\bin;%PATH%
```

**Windows (PowerShell):**
```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
```

> **Tip:** Add the export to your shell profile (`~/.zshrc`, `~/.bashrc`, or System Environment Variables on Windows) to make it permanent.

### Step 3: Install Dependencies

**macOS / Linux:**
```bash
./mvnw clean install -DskipTests
```

**Windows:**
```cmd
mvnw.cmd clean install -DskipTests
```

Or if you have Maven installed globally:
```bash
mvn clean install -DskipTests
```

### Step 4: Verify Setup

```bash
mvn compile test-compile
```

If this says `BUILD SUCCESS`, you're ready to write and run tests.

### Step 5: Run Your First Test (Verify Everything Works)

```bash
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="DemoQATextBoxAndButtonsTest#testTextBoxFormSubmission" -Dheadless=true
```

If this shows `Tests run: 1, Failures: 0` — your setup is complete! 🎉


---

## How to Write a Test (Step-by-Step)

This section walks you through creating a complete web test from scratch.

### Architecture: Who Does What

```
BasePage (waits, retries, scroll, JS — all mechanics handled here)
  └── TextBoxPage, ButtonsPage, etc. (page-specific locators + business actions)

BaseTest (browser open/close lifecycle)
  └── WebBaseTest (Selenium utilities for direct use)
        └── YourTest (lightweight: navigate → page action → assert)
```

**Key Principle:** Page classes are SELF-SUFFICIENT. They handle all waits, scrolls, retries, and JS interactions internally. Test classes are LIGHTWEIGHT — they only navigate, call page methods, and assert results.

### Step 1: Create a Page Object

Page Objects represent web pages. They hold locators, handle all interactions internally, and expose high-level business actions.

Create a file at `src/main/java/com/framework/pages/demoqa/MyPage.java`:

```java
package com.framework.pages.demoqa;

import com.framework.pages.BasePage;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.FindAll;
import org.openqa.selenium.support.PageFactory;
import java.util.List;

public class MyPage extends BasePage {

    // Single element using @FindBy
    @FindBy(id = "userName")
    private WebElement nameInput;

    @FindBy(css = "button#submit")
    private WebElement submitButton;

    // Multiple elements using @FindAll (matches ANY of the given locators)
    @FindAll({
        @FindBy(css = ".btn-primary"),
        @FindBy(css = ".btn-secondary")
    })
    private List<WebElement> allButtons;

    // Constructor — MUST call super(driver) + PageFactory.initElements
    public MyPage(WebDriver driver) {
        super(driver);                          // Gives access to BasePage utilities
        PageFactory.initElements(driver, this); // Initializes @FindBy elements
    }

    // Business actions — handle ALL mechanics internally
    public MyPage enterName(String name) {
        type(nameInput, name);  // BasePage.type() handles wait + retry
        return this;
    }

    public MyPage submitForm() {
        scrollToElement(submitButton);  // BasePage scrolls
        click(submitButton);             // BasePage clicks with retry + JS fallback
        return this;
    }

    public MyPage fillAndSubmit(String name) {
        enterName(name);
        submitForm();
        return this;
    }

    // Verification — self-contained checks
    public boolean isResultDisplayed() {
        return isDisplayedWithWait(outputElement, 5);
    }

    public int getButtonCount() {
        return allButtons.size();
    }
}
```

**Rules for Page Classes:**
- Always `extends BasePage` (gives you waits, retries, scroll, JS)
- Always call `PageFactory.initElements(driver, this)` in constructor
- All business logic lives HERE — not in test classes
- Handle scrolling, waiting, and click interception INTERNALLY
- Return `this` for method chaining (`page.enterName("x").submitForm()`)
- Never expose raw waits to the test class

### Step 2: Create a Test Class

Create a file at `src/test/java/com/framework/tests/web/demoqa/MyTest.java`:

```java
package com.framework.tests.web.demoqa;

import com.framework.base.WebBaseTest;
import com.framework.config.ConfigManager;
import com.framework.pages.demoqa.MyPage;
import org.testng.Assert;
import org.testng.annotations.Test;

public class MyTest extends WebBaseTest {

    @Test(description = "Verify form submission works",
          groups = {"smoke", "web"})
    public void testFormSubmission() {
        // 1. Navigate
        navigateTo(ConfigManager.getInstance().getProperty("demoqa.textbox.url"));

        // 2. Create page object (pass getDriver() for thread safety)
        MyPage page = new MyPage(getDriver());

        // 3. Call page business method (all mechanics handled inside)
        page.fillAndSubmit("John Doe");

        // 4. Assert result
        Assert.assertTrue(page.isResultDisplayed(), "Result should be visible");
    }
}
```

**Rules for Test Classes:**
- Always `extends WebBaseTest`
- Tests should be 5-15 lines max — navigate, act, assert
- Use `getDriver()` (thread-safe) when creating page objects
- NEVER handle waits, scrolls, or retries in test methods
- NEVER use `Thread.sleep()` in tests
- Use `ConfigManager` for URLs (not hardcoded strings)

### Step 3: Add Test to TestNG XML

Add your test class to a TestNG XML file (e.g., `testng-demoqa.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="My Suite" parallel="methods" thread-count="1" verbose="1">
    <listeners>
        <listener class-name="com.framework.listeners.TestListener"/>
        <listener class-name="com.framework.listeners.ExtentReportListener"/>
        <listener class-name="com.framework.listeners.RetryTransformer"/>
    </listeners>

    <test name="My Tests">
        <classes>
            <class name="com.framework.tests.web.demoqa.MyTest"/>
        </classes>
    </test>
</suite>
```

### Step 4: Run the Test

```bash
# Headless (no browser window)
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true

# With visible browser
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false

# Specific test only
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="MyTest#testFormSubmission" -Dheadless=true
```

### Step 5: View Results

```bash
open reports/AutomationReport.html    # Mac
start reports\AutomationReport.html   # Windows
```


---

## Test Data Configuration (Data-Driven Testing)

This framework uses **JSON files** for all test data. Each JSON file is an array of test entries — one entry per test iteration.

### Where Test Data Lives

```
src/test/resources/testdata/
├── demoqa-textbox.json      # Web: TextBox form data
├── demoqa-buttons.json      # Web: Button interaction data
├── login-data.json          # Web: Login credentials
├── users.json               # Web: Generic user data
├── api-create-users.json    # API: User creation payloads
└── api-registration.json    # API: Registration test data
```

### JSON File Format

Every JSON test data file follows this convention:

```json
[
  {
    "testId": "TC001",
    "description": "What this test case does",
    "field1": "value1",
    "field2": "value2"
  },
  {
    "testId": "TC002",
    "description": "Another test case",
    "field1": "different value",
    "field2": "different value"
  }
]
```

**Rules:**
- File must be a **JSON array** `[...]` (not an object `{...}`)
- Each entry is one **test iteration** (one row in the DataProvider)
- Keep data **flat** (one level deep) — avoid deeply nested objects
- Always include `testId` and `description` for traceability
- Never put secrets (passwords for real systems) in JSON — use `config.properties` for those

### Step-by-Step: Add Test Data for a New Test

**Step 1:** Create a JSON file in `src/test/resources/testdata/`:

```json
// File: src/test/resources/testdata/my-feature.json
[
  {
    "testId": "MF001",
    "description": "Valid scenario",
    "inputName": "John",
    "inputEmail": "john@test.com",
    "expectedResult": "success"
  },
  {
    "testId": "MF002",
    "description": "Invalid email scenario",
    "inputName": "Jane",
    "inputEmail": "not-an-email",
    "expectedResult": "failure"
  }
]
```

**Step 2:** Create a `@DataProvider` in your test class:

```java
@DataProvider(name = "myFeatureData")
public Object[][] myFeatureData() {
    return JsonReader.getTestData("my-feature.json");
}
```

**Step 3:** Use the DataProvider in your test method:

```java
@Test(dataProvider = "myFeatureData")
public void testMyFeature(Map<String, String> data) {
    String name = data.get("inputName");
    String email = data.get("inputEmail");
    String expected = data.get("expectedResult");

    // Use the data in your test
    type(By.id("name"), name);
    type(By.id("email"), email);
    click(By.id("submit"));

    if ("success".equals(expected)) {
        Assert.assertTrue(isDisplayed(By.id("success-msg")));
    } else {
        Assert.assertTrue(isDisplayed(By.id("error-msg")));
    }
}
```

**How it works:**
- `JsonReader.getTestData("file.json")` reads the JSON array
- Returns `Object[][]` — TestNG runs the test once per entry
- Each entry is passed as a `Map<String, String>` to the test method
- Access values using `data.get("fieldName")`

### Web Test Data Example (Complete)

```java
public class DemoQATextBoxAndButtonsTest extends WebBaseTest {

    @DataProvider(name = "textBoxData")
    public Object[][] textBoxData() {
        return JsonReader.getTestData("demoqa-textbox.json");
    }

    @Test(dataProvider = "textBoxData")
    public void testTextBoxDataDriven(Map<String, String> data) {
        navigateTo(config.getProperty("demoqa.textbox.url"));
        TextBoxPage page = new TextBoxPage(driver);

        page.enterFullName(data.get("fullName"));
        page.enterEmail(data.get("email"));
        page.enterCurrentAddress(data.get("currentAddress"));
        page.enterPermanentAddress(data.get("permanentAddress"));
        page.clickSubmit();

        Assert.assertTrue(page.isOutputDisplayed());
    }
}
```

### API Test Data Example (Complete)

```java
public class UserApiTest extends ApiBaseTest {

    @DataProvider(name = "createUsersData")
    public Object[][] createUsersData() {
        return JsonReader.getTestData("api-create-users.json");
    }

    @Test(dataProvider = "createUsersData")
    public void testCreateUserDataDriven(Map<String, String> data) {
        User user = User.builder()
                .name(data.get("name"))
                .job(data.get("job"))
                .build();

        Response response = ApiClient.post(requestSpec, "/users", user);

        int expectedStatus = Integer.parseInt(data.get("expectedStatus"));
        Assert.assertEquals(response.getStatusCode(), expectedStatus);
    }
}
```

### Tips for Test Data

| Do | Don't |
|----|-------|
| One JSON file per feature/page | One giant file for everything |
| Include `testId` for traceability | Use generic names like "test1" |
| Keep values realistic | Use "aaa", "123" (makes failures confusing) |
| Add both positive and negative cases | Only test happy paths |
| Use `config.properties` for credentials | Put passwords in JSON |
| Commit JSON files to Git | Ignore them in `.gitignore` |

---

## Running Tests

### Prerequisites (One-Time Setup per Terminal)

Before running any test, set Java 17 in your terminal:

**macOS / Linux:**
```bash
export JAVA_HOME=/opt/homebrew/Cellar/openjdk@17/17.0.19/libexec/openjdk.jdk/Contents/Home
```

**Windows (Command Prompt):**
```cmd
set JAVA_HOME=C:\Program Files\Java\jdk-17
```

**Windows (PowerShell):**
```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
```

Verify: `java --version` should show `17.x.x`

### Normal Mode (Headless)

Tests run without opening a visible browser window. Faster, suitable for CI/CD.

**macOS / Linux:**
```bash
# Run entire DemoQA suite
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true

# Run API tests
mvn test -DsuiteXmlFile=testng-api.xml

# Run all tests (web + API)
mvn test -DsuiteXmlFile=testng-all.xml -Dheadless=true

# Run a specific test CLASS
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest=DemoQAAdvancedInteractionsTest -Dheadless=true

# Run a specific test METHOD (include suiteXmlFile for report generation)
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="DemoQATextBoxAndButtonsTest#testTextBoxFormSubmission" -Dheadless=true

# Run multiple specific methods
mvn test -DsuiteXmlFile=testng-demoqa.xml \
  -Dtest="DemoQATextBoxAndButtonsTest#testTextBoxFormSubmission+testDoubleClick+testRightClick" \
  -Dheadless=true

# Run by test group (smoke, regression)
mvn test -Dgroups=smoke -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true
```

**Windows (use `^` for line continuation or write in one line):**
```cmd
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="DemoQAAdvancedInteractionsTest#testSimpleAlert" -Dheadless=true
```

### Normal Mode (Visible Browser)

Watch the browser automation in real-time. Useful for development and demonstration.

```bash
# Chrome (default) with visible window
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false

# Firefox
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false -Dbrowser=firefox

# Edge
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false -Dbrowser=edge
```

### Environment Selection

```bash
# QA environment (default)
mvn test -DsuiteXmlFile=testng-demoqa.xml -Denv=qa

# Production environment
mvn test -DsuiteXmlFile=testng-demoqa.xml -Denv=prod

# Using Maven profiles
mvn test -Pqa -Pweb
mvn test -Pprod -Papi
```

---

## Parallel Execution

Run multiple tests simultaneously to reduce total execution time.

### How It Works

- Each thread gets its **own browser instance** (via `ThreadLocal<WebDriver>` in `DriverManager`)
- Tests must be **independent** — no shared state between test methods
- API tests can safely run with high parallelism (no browser overhead)
- Web tests are limited by machine resources (CPU, RAM per browser)

### Method 1: Use the Parallel Suite XML

A pre-configured `testng-parallel.xml` is included:

```bash
# Run parallel suite (3 threads by default)
mvn test -DsuiteXmlFile=testng-parallel.xml -Dheadless=true

# Or use the Maven profile shorthand
mvn test -Pparallel -Dheadless=true
```

### Method 2: Override Thread Count from Command Line

Run any suite with custom parallelism using Maven Surefire properties:

```bash
# Run DemoQA tests with 4 parallel browser instances
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true \
  -Dparallel=methods -DthreadCount=4

# Run API tests with 5 parallel threads
mvn test -DsuiteXmlFile=testng-api.xml \
  -Dparallel=classes -DthreadCount=5

# Run all tests with 3 parallel threads
mvn test -DsuiteXmlFile=testng-all.xml -Dheadless=true \
  -Dparallel=tests -DthreadCount=3
```

### Method 3: Fork Multiple JVM Processes

For maximum isolation, run tests in separate JVM processes:

```bash
# Fork 2 JVM processes, each running tests in parallel
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true \
  -DforkCount=2 -DreuseForks=true
```

### Parallel Options Explained

| Option | What It Does | Best For |
|--------|-------------|----------|
| `parallel=methods` | Methods in same class run simultaneously | Independent test methods |
| `parallel=classes` | Different classes run simultaneously | Feature-level parallelism |
| `parallel=tests` | Different `<test>` blocks run simultaneously | Suite-level parallelism |
| `threadCount=N` | Number of threads (= browser instances for web) | Control resource usage |
| `forkCount=N` | Number of JVM processes | Full isolation |

### Creating Your Own Parallel Suite

Edit `testng-parallel.xml` or create a new XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="My Parallel Suite" parallel="classes" thread-count="4" verbose="1">

    <listeners>
        <listener class-name="com.framework.listeners.TestListener"/>
        <listener class-name="com.framework.listeners.ExtentReportListener"/>
        <listener class-name="com.framework.listeners.RetryTransformer"/>
    </listeners>

    <test name="Feature A">
        <classes>
            <class name="com.framework.tests.web.demoqa.DemoQATextBoxAndButtonsTest"/>
        </classes>
    </test>

    <test name="Feature B">
        <classes>
            <class name="com.framework.tests.web.demoqa.DemoQAAdvancedInteractionsTest"/>
        </classes>
    </test>
</suite>
```

### Recommended Thread Counts

| Scenario | thread-count | Why |
|----------|-------------|-----|
| Local dev machine (8GB RAM) | 2–3 | Each Chrome instance uses ~300MB |
| CI/CD (16GB RAM) | 4–6 | More headroom in containers |
| API tests only | 5–10 | No browser overhead, just HTTP calls |
| Selenium Grid (Docker) | 5–10 | Grid nodes handle the load |

### Rules for Parallel-Safe Tests

| Do | Don't |
|----|-------|
| Use `ThreadLocal` for shared objects | Use `static` mutable variables |
| Make each test fully independent | Depend on execution order (`priority` still works within a thread) |
| Navigate to URL in each test method | Rely on previous test's page state |
| Use unique test data per iteration | Share data between parallel tests |
| Use `@DataProvider(parallel = true)` for data-driven parallelism | Mix web and API in same thread pool |

---

## Debug Mode

### Method 1: Maven Surefire Debug (Terminal + IDE)

**Best for:** Debugging tests that only fail when run via Maven (not in IDE).

**Step 1:** Start Maven in debug-wait mode:

**macOS / Linux:**
```bash
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false \
  -Dtest="DemoQATextBoxAndButtonsTest#testTextBoxFormSubmission" \
  -Dmaven.surefire.debug
```

**Windows:**
```cmd
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false -Dtest="DemoQATextBoxAndButtonsTest#testTextBoxFormSubmission" -Dmaven.surefire.debug
```

Maven prints: `Listening for transport dt_socket at address: 5005` and **waits** for your IDE to connect.

**Step 2:** In IntelliJ IDEA:
1. Go to `Run → Edit Configurations → + → Remote JVM Debug`
2. Set Name: `Maven Debug`, Port: `5005`
3. Click OK, then click the **Debug** (🪲) button
4. Set breakpoints in your test file (click the line number gutter)
5. Test execution stops at breakpoints

**Step 3:** Use debug controls:
| Key | Action |
|-----|--------|
| F8 | Step Over (next line) |
| F7 | Step Into (enter method) |
| Shift+F8 | Step Out (exit method) |
| F9 | Resume (continue to next breakpoint) |
| Alt+F8 | Evaluate Expression (run code live) |

### Method 2: Custom Debug Port

**macOS / Linux:**
```bash
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false \
  -Dtest="DemoQAAdvancedInteractionsTest#testSimpleAlert" \
  "-Dmaven.surefire.debug=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:8000"
```

**Windows:**
```cmd
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false -Dtest="DemoQAAdvancedInteractionsTest#testSimpleAlert" "-Dmaven.surefire.debug=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:8000"
```

Connect from IDE on port `8000` instead of default `5005`.

### Method 3: IntelliJ Direct Debug (Easiest)

1. Open the project in IntelliJ (`File → Open → select pom.xml`)
2. Wait for indexing to complete
3. Open any test file (e.g., `DemoQATextBoxAndButtonsTest.java`)
4. Click the gutter (left margin) next to any line to set a **breakpoint** (red dot)
5. Right-click the test method → **Debug 'testTextBoxFormSubmission'**
6. The browser opens, automation runs, and pauses at your breakpoint
7. Inspect variables in the **Variables** panel
8. Use **Evaluate Expression** (Alt+F8): type `driver.getCurrentUrl()` to see live state

**VM Options** for IntelliJ Run Configuration:
```
-Dheadless=false -Denv=qa
```

### Method 4: VS Code Debug

**Step 1:** Install "Extension Pack for Java" from VS Code marketplace.

**Step 2:** Create `.vscode/launch.json` in your project root:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Debug DemoQA Test (Attach)",
      "request": "attach",
      "hostName": "localhost",
      "port": 5005
    }
  ]
}
```

**Step 3:** Set breakpoints in your test file (click the left gutter — red dots appear).

**Step 4:** Start Maven in debug mode from VS Code terminal:

**macOS / Linux:**
```bash
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false \
  -Dtest="DemoQAAdvancedInteractionsTest#testSimpleAlert" \
  -Dmaven.surefire.debug
```

**Windows:**
```cmd
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false -Dtest="DemoQAAdvancedInteractionsTest#testSimpleAlert" -Dmaven.surefire.debug
```

Wait until you see: `Listening for transport dt_socket at address: 5005`

**Step 5:** Press **F5** in VS Code to attach the debugger. Test starts and pauses at breakpoints.

**Step 6:** Use debug controls:
| Key (VS Code) | Action |
|-----|--------|
| F10 | Step Over (next line) |
| F11 | Step Into (enter method) |
| Shift+F11 | Step Out (exit method) |
| F5 | Continue (next breakpoint) |
| Shift+F5 | Stop debugging |

**Step 7:** Inspect variables in the **Variables** panel or type expressions in the **Debug Console**.

### Method 5: Non-Suspend Debug (Attach Later)

Test starts running immediately; you can attach debugger at any time:

**macOS / Linux:**
```bash
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false \
  "-Dmaven.surefire.debug=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
```

**Windows:**
```cmd
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false "-Dmaven.surefire.debug=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
```

Useful for long-running suites where you want to attach only when something goes wrong.


---

## Web Testing — Available Methods

All methods below are inherited when your test class extends `WebBaseTest`. Call them directly:

```java
public class MyTest extends WebBaseTest {
    @Test
    public void example() {
        navigateTo("https://demoqa.com/text-box");  // Directly available
        type(By.id("userName"), "Hello");             // Directly available
        click(By.id("submit"));                       // Directly available
    }
}
```

### Navigation

| Method | What it Does | Example |
|--------|-------------|---------|
| `navigateTo(url)` | Open a URL | `navigateTo("https://demoqa.com")` |
| `navigateBack()` | Click browser Back button | `navigateBack()` |
| `navigateForward()` | Click browser Forward button | `navigateForward()` |
| `refreshPage()` | Reload current page | `refreshPage()` |
| `getCurrentUrl()` | Get current page URL | `String url = getCurrentUrl()` |
| `getPageTitle()` | Get page title text | `String title = getPageTitle()` |
| `getPageSource()` | Get full HTML source | `String html = getPageSource()` |

### Clicking

| Method | What it Does | Example |
|--------|-------------|---------|
| `click(locator)` | Single click (waits for clickable) | `click(By.id("submit"))` |
| `doubleClick(locator)` | Double-click | `doubleClick(By.id("doubleClickBtn"))` |
| `rightClick(locator)` | Right-click (context menu) | `rightClick(By.id("rightClickBtn"))` |
| `jsClick(locator)` | Click via JavaScript (bypasses overlays) | `jsClick(By.id("hiddenBtn"))` |
| `clickAndHold(locator)` | Press and hold mouse button | `clickAndHold(By.id("slider"))` |
| `release(locator)` | Release held click | `release(By.id("target"))` |
| `moveToElementAndClick(locator)` | Hover then click | `moveToElementAndClick(By.id("menu"))` |

### Typing / Input

| Method | What it Does | Example |
|--------|-------------|---------|
| `type(locator, text)` | Clear field then type | `type(By.id("email"), "a@b.com")` |
| `typeWithoutClear(locator, text)` | Append text (no clear) | `typeWithoutClear(By.id("search"), "more")` |
| `clear(locator)` | Clear a field | `clear(By.id("name"))` |
| `clearWithKeys(locator)` | Clear using Ctrl+A, Delete | `clearWithKeys(By.id("field"))` |
| `sendKeys(locator, keys)` | Send keyboard keys | `sendKeys(By.id("input"), Keys.ENTER)` |
| `pressEnter(locator)` | Press Enter on element | `pressEnter(By.id("search"))` |
| `pressTab(locator)` | Press Tab on element | `pressTab(By.id("field1"))` |
| `pressEscape()` | Press Escape key globally | `pressEscape()` |

### Reading Element Data

| Method | What it Does | Example |
|--------|-------------|---------|
| `getText(locator)` | Get visible text | `String txt = getText(By.id("msg"))` |
| `getTextByJs(locator)` | Get text via JS (hidden text) | `String txt = getTextByJs(By.id("hidden"))` |
| `getAttribute(locator, attr)` | Get HTML attribute | `String val = getAttribute(By.id("input"), "value")` |
| `getCssValue(locator, prop)` | Get CSS property | `String color = getCssValue(By.id("el"), "color")` |
| `getTagName(locator)` | Get element tag | `String tag = getTagName(By.id("el"))` |
| `getInputValue(locator)` | Get input field value | `String val = getInputValue(By.id("name"))` |
| `getElementSize(locator)` | Get width & height | `Dimension d = getElementSize(By.id("box"))` |
| `getElementLocation(locator)` | Get X,Y coordinates | `Point p = getElementLocation(By.id("el"))` |

### Element State Checks

| Method | What it Does | Example |
|--------|-------------|---------|
| `isDisplayed(locator)` | Is element visible? | `boolean v = isDisplayed(By.id("popup"))` |
| `isEnabled(locator)` | Is element enabled? | `boolean e = isEnabled(By.id("btn"))` |
| `isSelected(locator)` | Is checkbox/radio checked? | `boolean s = isSelected(By.id("agree"))` |
| `isElementPresent(locator)` | Does element exist in DOM? | `boolean p = isElementPresent(By.id("x"))` |
| `hasClass(locator, class)` | Has specific CSS class? | `boolean c = hasClass(By.id("el"), "active")` |

### Dropdowns (Select Elements)

| Method | What it Does | Example |
|--------|-------------|---------|
| `selectByVisibleText(loc, text)` | Select by visible option text | `selectByVisibleText(By.id("color"), "Red")` |
| `selectByValue(loc, value)` | Select by value attribute | `selectByValue(By.id("color"), "red")` |
| `selectByIndex(loc, index)` | Select by position (0-based) | `selectByIndex(By.id("color"), 2)` |
| `getSelectedOptionText(loc)` | Get current selection text | `String sel = getSelectedOptionText(By.id("dd"))` |
| `getSelectedOptionValue(loc)` | Get current selection value | `String val = getSelectedOptionValue(By.id("dd"))` |
| `getAllOptionTexts(loc)` | Get all option texts as list | `List<String> opts = getAllOptionTexts(By.id("dd"))` |
| `deselectAll(loc)` | Deselect all (multi-select) | `deselectAll(By.id("multi"))` |
| `isMultiSelect(loc)` | Is it a multi-select? | `boolean m = isMultiSelect(By.id("dd"))` |

### Checkboxes & Radio Buttons

| Method | What it Does | Example |
|--------|-------------|---------|
| `check(locator)` | Check only if unchecked | `check(By.id("agree"))` |
| `uncheck(locator)` | Uncheck only if checked | `uncheck(By.id("newsletter"))` |
| `toggleCheckbox(locator)` | Toggle regardless of state | `toggleCheckbox(By.id("option"))` |

### Alerts & Popups

| Method | What it Does | When to Use |
|--------|-------------|-------------|
| `acceptAlert()` | Click OK on alert | Simple alert with just OK |
| `dismissAlert()` | Click Cancel on confirm | Confirm dialog (OK/Cancel) |
| `getAlertText()` | Read alert message | Before accepting/dismissing |
| `typeInAlert(text)` | Type in prompt + click OK | Prompt with text input |
| `typeInAlertAndDismiss(text)` | Type in prompt + click Cancel | Type but cancel |
| `waitForAlert()` | Wait and get Alert object | When alert has delay |
| `waitForAlert(seconds)` | Wait with custom timeout | Timed alerts |
| `waitForTimedAlert(seconds)` | Wait for delayed alert | setTimeout alerts |
| `isAlertPresent()` | Check if alert exists | Conditional handling |
| `acceptAlertIfPresent()` | Accept if exists, skip if not | Handle unexpected alerts |
| `dismissAlertIfPresent()` | Dismiss if exists, skip if not | Clean up alerts |
| `getAlertTextAndAccept()` | Read text + click OK | Verify message then close |
| `getAlertTextAndDismiss()` | Read text + click Cancel | Verify message then cancel |
| `handleAuthenticationAlert(user, pass)` | Handle Basic Auth popup | HTTP auth dialogs |

**Alert Example:**
```java
// Simple alert
click(By.id("alertBtn"));
acceptAlert();

// Confirm alert
click(By.id("confirmBtn"));
String msg = getAlertTextAndDismiss();  // Read and cancel

// Prompt alert
click(By.id("promptBtn"));
typeInAlert("My answer");  // Types and clicks OK

// Timed alert (appears after delay)
click(By.id("timerBtn"));
Alert alert = waitForTimedAlert(10);  // Wait up to 10 seconds
alert.accept();
```

### Waits

| Method | What it Does | Example |
|--------|-------------|---------|
| `waitForVisible(locator)` | Wait until element visible | `waitForVisible(By.id("loader"))` |
| `waitForVisible(locator, secs)` | Custom timeout | `waitForVisible(By.id("el"), 20)` |
| `waitForClickable(locator)` | Wait until clickable | `waitForClickable(By.id("btn"))` |
| `waitForPresence(locator)` | Wait until in DOM | `waitForPresence(By.id("hidden"))` |
| `waitForInvisible(locator)` | Wait until disappears | `waitForInvisible(By.id("spinner"))` |
| `waitForTextPresent(loc, text)` | Wait for specific text | `waitForTextPresent(By.id("msg"), "Done")` |
| `waitForUrlContains(text)` | Wait for URL change | `waitForUrlContains("/dashboard")` |
| `waitForTitleContains(text)` | Wait for title change | `waitForTitleContains("Home")` |
| `waitForPageLoad()` | Wait for document.readyState | `waitForPageLoad()` |
| `waitForAjax()` | Wait for jQuery AJAX complete | `waitForAjax()` |
| `fluentWait(loc, secs, pollMs)` | Custom poll interval | `fluentWait(By.id("el"), 15, 500)` |
| `hardWait(ms)` | Fixed sleep (avoid if possible) | `hardWait(1000)` |

### Frames & Iframes

| Method | What it Does | Example |
|--------|-------------|---------|
| `switchToFrame(locator)` | Switch by element locator | `switchToFrame(By.id("frame1"))` |
| `switchToFrame(index)` | Switch by index (0-based) | `switchToFrame(0)` |
| `switchToFrame(name)` | Switch by name/ID string | `switchToFrame("myFrame")` |
| `switchToFrame(element)` | Switch by WebElement | `switchToFrame(frameElement)` |
| `switchToDefaultContent()` | Back to main page | `switchToDefaultContent()` |
| `switchToParentFrame()` | Back to parent frame | `switchToParentFrame()` |
| `waitAndSwitchToFrame(loc)` | Wait then switch | `waitAndSwitchToFrame(By.id("f"))` |

**Frame Example:**
```java
switchToFrame(By.id("frame1"));          // Enter frame
String text = getText(By.id("heading")); // Read inside frame
switchToDefaultContent();                 // Back to main page
```

### Windows & Tabs

| Method | What it Does | Example |
|--------|-------------|---------|
| `getCurrentWindowHandle()` | Get current window ID | `String main = getCurrentWindowHandle()` |
| `getAllWindowHandles()` | Get all window IDs | `Set<String> handles = getAllWindowHandles()` |
| `switchToWindow(handle)` | Switch to specific window | `switchToWindow(mainWindow)` |
| `switchToNewWindow()` | Switch to newly opened window | `switchToNewWindow()` |
| `switchToWindowByTitle(title)` | Switch by page title | `switchToWindowByTitle("New Page")` |
| `switchToWindowByUrl(urlPart)` | Switch by URL content | `switchToWindowByUrl("/checkout")` |
| `openNewTab()` | Open empty new tab | `openNewTab()` |
| `openNewWindow()` | Open empty new window | `openNewWindow()` |
| `closeCurrentWindow()` | Close current tab/window | `closeCurrentWindow()` |
| `closeAllExcept(handle)` | Close all others | `closeAllExcept(mainWindow)` |
| `getWindowCount()` | Count open windows | `int count = getWindowCount()` |

**Window Example:**
```java
String mainWindow = getCurrentWindowHandle();
click(By.id("openNewTab"));
switchToNewWindow();
// Do something in new tab
closeCurrentWindow();
switchToWindow(mainWindow);
```

### Mouse Actions

| Method | What it Does | Example |
|--------|-------------|---------|
| `hoverOver(locator)` | Hover/mouseover | `hoverOver(By.id("menu"))` |
| `dragAndDrop(source, target)` | Drag and drop | `dragAndDrop(By.id("src"), By.id("dest"))` |
| `dragAndDropByOffset(loc, x, y)` | Drag by pixels | `dragAndDropByOffset(By.id("el"), 100, 0)` |
| `scrollToElement(locator)` | Scroll element into view | `scrollToElement(By.id("footer"))` |
| `scrollByAmount(x, y)` | Scroll by pixels | `scrollByAmount(0, 500)` |
| `keyboardShortcut(mod, key)` | Key combo | `keyboardShortcut(Keys.CONTROL, "a")` |

### Screenshots

| Method | What it Does | Example |
|--------|-------------|---------|
| `captureScreenshotAsBase64()` | Full page as Base64 | `String b64 = captureScreenshotAsBase64()` |
| `captureScreenshotAsFile()` | Full page as File | `File f = captureScreenshotAsFile()` |
| `captureScreenshotAsBytes()` | Full page as bytes | `byte[] img = captureScreenshotAsBytes()` |
| `captureElementScreenshot(loc)` | Single element only | `File f = captureElementScreenshot(By.id("chart"))` |

### File Upload

| Method | What it Does | Example |
|--------|-------------|---------|
| `uploadFile(locator, path)` | Upload via file input | `uploadFile(By.id("fileInput"), "/path/to/file.pdf")` |
| `uploadFileHiddenInput(loc, path)` | Upload hidden input | `uploadFileHiddenInput(By.id("hidden"), "/path/file.pdf")` |

### Cookies

| Method | What it Does | Example |
|--------|-------------|---------|
| `getAllCookies()` | Get all cookies | `Set<Cookie> cookies = getAllCookies()` |
| `getCookie(name)` | Get specific cookie | `Cookie c = getCookie("session_id")` |
| `addCookie(name, value)` | Add a cookie | `addCookie("lang", "en")` |
| `deleteCookie(name)` | Delete one cookie | `deleteCookie("tracking")` |
| `deleteAllCookies()` | Delete all cookies | `deleteAllCookies()` |

### Browser Window Management

| Method | What it Does | Example |
|--------|-------------|---------|
| `maximizeWindow()` | Maximize browser | `maximizeWindow()` |
| `minimizeWindow()` | Minimize browser | `minimizeWindow()` |
| `fullScreenWindow()` | Full screen mode | `fullScreenWindow()` |
| `setWindowSize(w, h)` | Set specific size | `setWindowSize(1024, 768)` |
| `getWindowSize()` | Get current size | `Dimension d = getWindowSize()` |

### Table Operations

| Method | What it Does | Example |
|--------|-------------|---------|
| `getTableCellText(loc, row, col)` | Get cell text | `String cell = getTableCellText(By.tagName("table"), 1, 2)` |
| `getTableData(loc)` | Get all table data | `List<List<String>> data = getTableData(By.id("t"))` |
| `getTableHeaders(loc)` | Get header texts | `List<String> hdrs = getTableHeaders(By.id("t"))` |
| `getTableRowCount(loc)` | Count data rows | `int rows = getTableRowCount(By.id("t"))` |


### JavaScript Executor (JsExecutor)

A separate utility class for JavaScript-based interactions. Create an instance in your test:

```java
JsExecutor js = new JsExecutor(driver);
js.scrollToBottom();
js.click(element);
```

| Category | Methods |
|----------|---------|
| **Scrolling** | `scrollToTop()`, `scrollToBottom()`, `scrollBy(x,y)`, `scrollIntoView(element)`, `scrollIntoViewSmooth(element)`, `scrollInsideElement(container, pos)`, `isAtBottom()`, `getPageHeight()` |
| **Click** | `click(element)`, `click(locator)`, `doubleClick(element)`, `rightClick(element)`, `clickAtCoordinates(x,y)` |
| **Input/Forms** | `setValue(element, text)`, `setValueWithEvent(element, text)`, `getValue(element)`, `clearField(element)`, `submitForm(form)`, `setCheckbox(element, bool)`, `selectOptionByValue(select, val)` |
| **DOM** | `setAttribute(el, attr, val)`, `removeAttribute(el, attr)`, `addClass(el, cls)`, `removeClass(el, cls)`, `setInnerHTML(el, html)`, `getTextContent(el)`, `removeElement(el)` |
| **Visibility** | `showElement(el)`, `hideElement(el)`, `makeVisible(el)`, `enable(el)`, `disable(el)`, `isInViewport(el)`, `highlight(el)`, `flash(el, times)` |
| **Events** | `dispatchEvent(el, type)`, `dispatchMouseEvent(el, type)`, `focus(el)`, `blur(el)`, `triggerChange(el)`, `simulateHover(el)` |
| **Storage** | `setLocalStorageItem(key, val)`, `getLocalStorageItem(key)`, `clearLocalStorage()`, `setSessionStorageItem(key, val)`, `clearSessionStorage()` |
| **Shadow DOM** | `getShadowRoot(host)`, `findInShadowRoot(host, css)`, `clickInShadowDom(host, css)` |
| **Page Info** | `getReadyState()`, `isPageLoaded()`, `getViewportWidth()`, `getUserAgent()`, `getDocumentTitle()` |
| **Navigation** | `openInNewTab(url)`, `navigateTo(url)`, `reloadPage()`, `goBack()`, `goForward()` |
| **Advanced** | `html5DragAndDrop(src, target)`, `getCanvasAsBase64(canvas)`, `waitForElementWithObserver(css, timeout)` |

---

### Assertions Utility

Dedicated class for both hard and soft assertions. Keeps test classes clean.

```java
import com.framework.utils.Assertions;
```

**Hard Assertions** (fail immediately — use when test cannot continue):
```java
Assertions.assertEquals(page.getTitle(), "Dashboard", "Title mismatch");
Assertions.assertTrue(page.isDisplayed(), "Page should be visible");
Assertions.assertContains(message, "success", "Should contain success");
Assertions.assertNotContains(text, "error", "Should NOT contain error");
Assertions.assertGreaterThan(count, 0, "Should have records");
Assertions.assertNotEmpty(list, "List should have items");
Assertions.assertListSize(users, 5, "Should have 5 users");
Assertions.assertStatusCode(response.getStatusCode(), 200);
Assertions.assertNotNull(token, "Token should exist");
```

**Soft Assertions** (collect all failures, report together at the end):
```java
Assertions.soft().assertTrue(page.isNameDisplayed(), "Name visible");
Assertions.soft().assertEquals(page.getEmail(), "john@test.com", "Email");
Assertions.soft().assertTrue(page.isActive(), "Active status");
Assertions.assertAll();  // MUST call — reports all failures at once
```

### Network Interceptor

Captures browser network calls (XHR/Fetch) during test execution.

```java
import com.framework.utils.NetworkInterceptor;
import com.framework.utils.NetworkInterceptor.NetworkEntry;

NetworkInterceptor network = new NetworkInterceptor(getDriver());

// Basic capture (URLs + timing)
network.startCapture();
page.clickSubmitButton();
Thread.sleep(2000);
boolean called = network.hasCallToUrl("/api/users");
int totalCalls = network.getCapturedCallCount();

// Detailed capture (HTTP method + status code)
network.installDetailedInterceptor();
page.clickSubmitButton();
Thread.sleep(2000);
List<NetworkEntry> posts = network.getDetailedCallsByMethod("POST");
List<NetworkEntry> errors = network.getDetailedCallsByStatus(500);
boolean created = network.hasCallWithStatus(201);
boolean apiCalled = network.hasCallWithMethodAndUrl("POST", "/api/users");
```

---

## API Testing — Available Methods

### How to Write an API Test (Step-by-Step)

```
Step 1: Create POJO models for request/response
Step 2: Create endpoint constants
Step 3: Write test class extending ApiBaseTest
Step 4: Run with: mvn test -DsuiteXmlFile=testng-api-dummyjson.xml
```

### Architecture

```
ApiBaseTest (sets up requestSpec with base URL, content type, logging)
  └── YourApiTest (uses ApiClient methods + POJO models)

POJO Models:
  LoginRequest.java    → Serializes to JSON for request body (Lombok @Builder)
  LoginResponse.java   → Deserializes from JSON response (response.as(Class))
  Product.java         → Used for both serialization and deserialization
```

### Step 1: Create POJO Models

**Request POJO (Serialization: Java → JSON):**
```java
@Data @Builder @NoArgsConstructor @AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)  // Skip null fields in JSON
public class LoginRequest {
    private String username;
    private String password;
    private Integer expiresInMins;
}
```

**Response POJO (Deserialization: JSON → Java):**
```java
@Data @NoArgsConstructor @AllArgsConstructor
@JsonIgnoreProperties(ignoreUnknown = true)  // Ignore extra fields in response
public class LoginResponse {
    private String accessToken;
    private String refreshToken;
    private Integer id;
    private String username;
    private String email;
    private String firstName;
    private String lastName;
}
```

### Step 2: Create Endpoint Constants

```java
public final class DummyJsonEndpoints {
    public static final String LOGIN = "/auth/login";
    public static final String AUTH_ME = "/auth/me";
    public static final String PRODUCTS = "/products";
    public static final String PRODUCTS_ADD = "/products/add";

    public static String productById(int id) {
        return PRODUCTS + "/" + id;
    }
}
```

### Step 3: Write API Test

```java
public class MyApiTest extends ApiBaseTest {

    @Test
    public void testLoginAndAccessProtectedResource() {
        // SERIALIZE: Build request body using POJO
        LoginRequest request = LoginRequest.builder()
                .username("emilys")
                .password("emilyspass")
                .build();

        // Send POST request (POJO auto-serialized to JSON)
        Response response = ApiClient.post(requestSpec, "/auth/login", request);
        Assertions.assertStatusCode(response.getStatusCode(), 200);

        // DESERIALIZE: Map response JSON → POJO
        LoginResponse loginResponse = response.as(LoginResponse.class);
        String token = loginResponse.getAccessToken();

        // Use token for authorized request
        RequestSpecification authSpec = getAuthenticatedSpec(token);
        Response meResponse = ApiClient.get(authSpec, "/auth/me");
        Assertions.assertStatusCode(meResponse.getStatusCode(), 200);
    }
}
```

### Step 4: Run

```bash
mvn test -DsuiteXmlFile=testng-api-dummyjson.xml
```

### POJO Serialization vs Deserialization

| Direction | What Happens | When Used | Example |
|-----------|-------------|-----------|---------|
| **Serialization** | Java Object → JSON | Sending request body (POST/PUT) | `ApiClient.post(spec, url, myPojo)` |
| **Deserialization** | JSON → Java Object | Reading response body | `response.as(MyPojo.class)` |

**Serialization example (building request body):**
```java
Product product = Product.builder()
        .title("New Phone")
        .price(999.99)
        .category("smartphones")
        .build();
// RestAssured converts this to: {"title":"New Phone","price":999.99,"category":"smartphones"}
Response response = ApiClient.post(requestSpec, "/products/add", product);
```

**Deserialization example (reading response):**
```java
Response response = ApiClient.get(requestSpec, "/products/1");
Product product = response.as(Product.class);  // JSON → Java object
String title = product.getTitle();              // Access fields with getters
Double price = product.getPrice();
```

**Deserialize a list:**
```java
List<Product> products = response.jsonPath().getList("products", Product.class);
Product first = products.get(0);
```

### Authentication & Authorization Patterns

```java
// 1. Login and get token
LoginRequest req = LoginRequest.builder().username("emilys").password("emilyspass").build();
Response loginResp = ApiClient.post(requestSpec, "/auth/login", req);
String token = loginResp.as(LoginResponse.class).getAccessToken();

// 2. Use token for authorized requests
RequestSpecification authSpec = getAuthenticatedSpec(token);
Response protectedResp = ApiClient.get(authSpec, "/auth/me");

// 3. Without token → 401 Unauthorized
Response noTokenResp = ApiClient.get(requestSpec, "/auth/me");
Assertions.assertStatusCode(noTokenResp.getStatusCode(), 401);

// 4. Refresh token
String body = "{\"refreshToken\": \"" + refreshToken + "\"}";
Response refreshResp = ApiClient.postWithStringBody(requestSpec, "/auth/refresh", body);
String newToken = refreshResp.jsonPath().getString("accessToken");
```

### ApiClient — All Available Methods

| Category | Methods |
|----------|---------|
| **HTTP Verbs** | `get()`, `post()`, `put()`, `patch()`, `delete()`, `head()`, `options()` |
| **With Params** | `get(spec, url, queryParams)`, `getWithPathParams()`, `getWithHeaders()` |
| **POST Variants** | `postWithStringBody()`, `postForm()`, `postMultipart()`, `postXml()` |
| **Auth** | `getWithBasicAuth()`, `getWithBearerToken()`, `postWithBearerToken()`, `getWithApiKey()` |
| **Response** | `extractJsonPath()`, `extractBodyAs()`, `extractHeader()`, `getResponseTime()` |
| **Validation** | `validateStatusCode()`, `validateBody()`, `validateContentType()` |
| **Spec Builders** | `buildSpec()`, `buildSpecWithToken()`, `buildSpecWithLogging()`, `buildSpecRelaxedHttps()` |
| **Retry** | `getWithRetry()`, `pollUntilBodyContains()` |
| **GraphQL** | `graphqlQuery()`, `graphqlQuery(query, variables)` |

### API Test Data (JSON-Driven)

Same pattern as web tests — use `JsonReader.getTestData()`:

```java
@DataProvider(name = "createProductsData")
public Object[][] createProductsData() {
    return JsonReader.getTestData("api-products.json");
}

@Test(dataProvider = "createProductsData")
public void testCreateProductDataDriven(Map<String, String> data) {
    Product product = Product.builder()
            .title(data.get("title"))
            .price(Double.parseDouble(data.get("price")))
            .category(data.get("category"))
            .build();
    Response response = ApiClient.post(requestSpec, "/products/add", product);
    Assertions.assertStatusCode(response.getStatusCode(), 201);
}
```

### API Report — Request/Response Logging

Every API call is **automatically captured** in the ExtentReport with full details:
- Request method, URL, headers, cookies, body
- Response status code, headers, cookies, body

This is handled by `ApiReportFilter` — attached automatically in `ApiBaseTest`. No extra code needed in your tests.

**What you see in the report for each API call:**
```
METHOD: POST
URI: https://dummyjson.com/auth/login

--- REQUEST HEADERS ---
Accept: application/json
Content-Type: application/json

--- REQUEST BODY ---
{"username":"emilys","password":"emilyspass","expiresInMins":60}

STATUS: 200 HTTP/1.1 200 OK
TIME: 523ms

--- RESPONSE HEADERS ---
Content-Type: application/json; charset=utf-8
Set-Cookie: accessToken=eyJhb...; Path=/; HttpOnly

--- RESPONSE BODY ---
{"accessToken":"eyJhb...","refreshToken":"eyJhb...","id":1,"username":"emilys"...}
```

---

## Configuration

### config.properties (Base Settings)

```properties
env=qa
browser=chrome
headless=false
explicit.wait.timeout=10
page.load.timeout=30
retry.count=1
```

### qa.properties (Environment-Specific)

```properties
base.url=https://demoqa.com
api.base.url=https://dummyjson.com
api.username=emilys
api.password=emilyspass
demoqa.textbox.url=https://demoqa.com/text-box
demoqa.buttons.url=https://demoqa.com/buttons
demoqa.alerts.url=https://demoqa.com/alerts
# ... more page URLs
```

### System Property Overrides

Any property can be overridden from the command line:
```bash
mvn test -Dbrowser=firefox -Dheadless=true -Denv=staging
```

System properties always take **highest precedence** over file properties.

---

## Reports & Logs

| Output | Location | What it Contains |
|--------|----------|-----------------|
| HTML Report | `reports/AutomationReport.html` | ExtentReports with screenshots |
| TestNG Reports | `target/surefire-reports/` | XML/HTML TestNG reports |
| Logs | `logs/automation.log` | Timestamped execution log |
| Screenshots | `screenshots/` | Failure screenshots (auto-captured) |

### How ExtentReport Works

ExtentReport is generated **automatically** after every test run via `ExtentReportListener`. No extra commands or configuration needed.

**What gets captured automatically:**
- ✅ Test pass/fail/skip status
- ✅ Screenshot embedded on failure (Base64 — viewable directly in HTML)
- ✅ Screenshot saved as PNG file in `screenshots/` folder
- ✅ System info (environment, browser, OS, Java version)
- ✅ Execution time per test
- ✅ Test categories/groups

### Using ExtentReport in Your Tests (Logging Steps)

To add **step-by-step logs** that appear in the report, use `ExtentReportListener` static methods inside your test:

```java
import com.framework.listeners.ExtentReportListener;

public class MyTest extends WebBaseTest {

    @Test
    public void testSomething() {
        // Log a test step (appears as "Step: ..." in report)
        ExtentReportListener.logStep("Navigate to login page");
        navigateTo("https://example.com/login");

        // Log general info
        ExtentReportListener.logInfo("Using credentials for user: admin");
        type(By.id("username"), "admin");

        ExtentReportListener.logStep("Click login button");
        click(By.id("login"));

        ExtentReportListener.logStep("Verify dashboard is displayed");
        Assert.assertTrue(isDisplayed(By.id("dashboard")));
    }
}
```

**Available logging methods:**

| Method | What it Does | Appears in Report As |
|--------|-------------|---------------------|
| `ExtentReportListener.logStep("text")` | Log a test step | `Step: text` (INFO level) |
| `ExtentReportListener.logInfo("text")` | Log general info | `text` (INFO level) |
| `ExtentReportListener.getTest()` | Get the ExtentTest object for custom logging | Direct access to ExtentTest API |

**Custom logging with ExtentTest directly:**

```java
@Test
public void testAdvancedLogging() {
    ExtentTest test = ExtentReportListener.getTest();

    test.info("Starting test with custom data");
    test.pass("Step 1 completed successfully");
    test.warning("Slow page load detected");
    // test.fail() is called automatically on assertion failure
}
```

### Running Tests with Report Generation

Reports are generated for **any** test run. The key requirement is that `ExtentReportListener` must be registered in the TestNG XML `<listeners>` section.

```bash
# Run with suite XML (listeners are registered → report generated)
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true

# ⚠️ Running with -Dtest= ONLY (no suiteXmlFile) may skip listeners!
# Always include the suite XML file:
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="MyTest#myMethod" -Dheadless=true
```

### Viewing the Report

After test execution:

```bash
# Mac
open reports/AutomationReport.html

# Linux
xdg-open reports/AutomationReport.html

# Windows
start reports\AutomationReport.html
```

### What the Report Shows on Failure

When a test **FAILS**, the report automatically captures:
1. **Error message** — The assertion failure text
2. **Stack trace** — Full exception trace
3. **Screenshot** — Browser state at the exact moment of failure (embedded as Base64 image)
4. **All logged steps** — Every `logStep()` / `logInfo()` call before the failure

### Screenshot Behavior

| Scenario | Screenshot Captured? | Saved To |
|----------|---------------------|----------|
| Test PASSES | ❌ No | — |
| Test FAILS | ✅ Yes (automatic) | `screenshots/testMethodName_timestamp.png` + embedded in report |
| Test SKIPPED | ❌ No | — |

### Tips

| Do | Don't |
|----|-------|
| Add `logStep()` before each major action | Log every single line (makes report noisy) |
| Use descriptive step messages | Use vague messages like "step 1", "step 2" |
| Always run via suite XML for full report | Run with `-Dtest=` only (may miss listeners) |
| Open report in browser after run | Forget to check report on CI (upload as artifact) |
| Delete old `reports/` folder before re-runs (or it overwrites) | Keep old reports mixed in |

Open `reports/AutomationReport.html` in any browser after test execution.

---

## CI/CD & Docker

### GitHub Actions

The workflow at `.github/workflows/test.yml` runs:
- **API tests** on every push
- **Web tests** with cross-browser matrix (Chrome, Firefox, Edge)
- **Selenium Grid tests** using service containers

### Docker (Selenium Grid)

```bash
# Start Selenium Grid with Chrome, Firefox, Edge nodes
docker-compose up -d

# Run tests against the grid
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dgrid.url=http://localhost:4444/wd/hub

# Stop grid
docker-compose down
```

### Docker (Standalone Test Runner)

```bash
# Build the test image
docker build -t automation-tests .

# Run tests in container
docker run --rm automation-tests -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true
```

---

## Quick Reference Commands

```bash
# === MOST COMMON ===
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=true          # All DemoQA headless
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dheadless=false         # Watch browser
mvn test -DsuiteXmlFile=testng-api-dummyjson.xml                    # API only (DummyJSON)
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="DemoQATextBoxAndButtonsTest#testDoubleClick" -Dheadless=true  # Single test

# === PARALLEL ===
mvn test -DsuiteXmlFile=testng-parallel.xml -Dheadless=true        # Parallel suite
mvn test -Pparallel -Dheadless=true                                 # Same via profile
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dparallel=methods -DthreadCount=3 -Dheadless=true  # Custom parallel

# === DEBUG ===
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dtest="MyTest#myMethod" -Dmaven.surefire.debug  # Debug on port 5005

# === CROSS-BROWSER ===
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dbrowser=firefox -Dheadless=true  # Firefox
mvn test -DsuiteXmlFile=testng-demoqa.xml -Dbrowser=edge -Dheadless=true     # Edge

# === VIEW REPORT (after any test run) ===
open reports/AutomationReport.html                                  # Mac
xdg-open reports/AutomationReport.html                              # Linux
start reports\AutomationReport.html                                 # Windows

# === CODE QUALITY ===
mvn checkstyle:check                                                # Run Checkstyle
mvn spotbugs:check                                                  # Run SpotBugs
```
