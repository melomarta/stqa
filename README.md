# STQA - Software Testing and Quality Assurance

A comprehensive collection of practicals covering Manual Testing and Automation Testing using Selenium WebDriver.

---

## MANUAL TESTING

---

### Practical 1: Implementation of Black Box Testing

**Description:** This practical demonstrates Black Box Testing techniques using Boundary Value Analysis (BVA) and Equivalence Class Partitioning (ECP). These techniques help identify test cases at the boundaries and partitions of input domains to find potential defects without knowing the internal structure of the application.

**Prepare test cases for the below given applications using Boundary Value Analysis and Equivalence Class Partitioning:**

#### BMI Calculator

| Parameter | Details |
|-----------|---------|
| **Input** | Person's Weight and Height |
| **Output** | Body Mass Index |
| **Weight Range** | 40 kg to 100 kg |
| **Height Range** | 4 ft to 6.5 ft |

---

### Practical 2: Triangle Problem

**Description:** The Triangle Problem is a classic testing problem that accepts three integers representing the sides of a triangle and determines the type of triangle formed. This practical helps understand decision-based testing and boundary conditions.

**Problem Statement:** Triangle Problem accepts three integers – a, b, c as three sides of the triangle. It returns the type of triangle (Scalene, Isosceles, Equilateral, Not a Triangle) formed by a, b, c.

---

### Practical 3: Implementation of White Box Testing

**Description:** This practical covers White Box Testing techniques including Control Flow Analysis and Cyclomatic Complexity calculation. White Box Testing examines the internal structure of an application to design test cases based on the code logic.

#### Control Flow Analysis and Cyclomatic Complexity

**Code:**

```
IF A=354
    THEN IF B>C
        THEN A=B
    ELSE A=C
    ENDIF
ENDIF
PRINT A
```

**Cyclomatic Complexity Calculation:**

We can calculate the cyclomatic complexity using the control flow graph. In the control flow shown below there are 7 nodes (shapes) and 8 edges (lines).

Using the formula: `((no. of edges – no. of nodes) + 2)`

Calculation: `(8-7) + 2 = 1 + 2 = 3`

---

### Practical 4: Test Cases on ATM Machine using Unit and System Testing

**Description:** This practical demonstrates how to create test cases for an ATM Machine using both Unit Testing and System Testing approaches. Unit Testing focuses on individual components while System Testing validates the complete integrated system.

#### Unit Testing

Unit tests verify individual functionalities like PIN validation, balance inquiry, withdrawal limits, etc.

#### System Testing

System tests validate the complete ATM workflow including card insertion, authentication, transaction processing, and receipt generation.

---

### Practical 5: Test Cases on Gmail Login Page using Unit and System Testing

**Description:** This practical focuses on creating comprehensive test cases for the Gmail Login Page. It covers both Unit Testing for individual form elements and System Testing for the complete login workflow.

#### Unit Testing

Unit tests for Gmail login include validation of email field, password field, "Forgot Password" link, and error message displays.

#### System Testing

System tests validate the complete login process including successful login, failed login attempts, session management, and security features.

---

### Practical 6: Test Cases on Calculator using Unit and System Testing

**Description:** This practical demonstrates creating test cases for a Calculator application. Unit Testing covers individual arithmetic operations while System Testing validates the complete calculator functionality.

#### Unit Testing

Unit tests verify each operation: addition, subtraction, multiplication, division, and special cases like division by zero.

#### System Testing

System tests validate complete calculator workflows including chained operations, memory functions, and display accuracy.

---

## AUTOMATION TESTING

---

### Practical 7: Introduction to Selenium

**Description:** This practical provides a step-by-step guide to installing Selenium IDE and setting up the Selenium WebDriver environment. Selenium is a popular open-source automation testing framework for web applications.

**Write down the steps and process of Selenium IDE Installation on any browser (e.g., Firefox):**

#### Selenium Installation (3-Step Process)

1. Install Java SDK
2. Install Eclipse
3. Install Selenium WebDriver Files

#### Step 1: Install JDK/Java

Download and install the latest Java Development Kit (JDK) from Oracle's website.

#### Step 2: Install Eclipse

Download Eclipse IDE from the official Eclipse website and install it.

#### Step 3: Download the Selenium Java Client Driver

Download the Selenium WebDriver Java bindings from the official Selenium website.

---

### Practical 8: Record and Run Test Cases on Login Page (Mozilla Firefox)

**Description:** This practical demonstrates how to create and run automated test cases for a login page using Selenium WebDriver with Firefox browser. It covers browser initialization, element location, user actions, and test verification.

#### Setup Instructions

1. Open Eclipse IDE with WebDriver and create a new Project named "Selenium"
2. Right-click on the newly created project and select **New > Package**, name it "newpackage"
3. Create a new Java class under the package by right-clicking and selecting **New > Class**, name it "MyClass"

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;

public class newclass {
    public static void main(String[] args) {

        // Set up Firefox driver (auto-downloads in Selenium 4.6+)
        WebDriver driver = new FirefoxDriver();

        // Open demo login page
        driver.get("https://practicetestautomation.com/practice-test-login/");

        // Maximize browser
        driver.manage().window().maximize();

        // Enter username
        WebElement username = driver.findElement(By.id("username"));
        username.sendKeys("student");

        // Enter password
        WebElement password = driver.findElement(By.id("password"));
        password.sendKeys("Password123");

        // Click login button
        WebElement loginBtn = driver.findElement(By.id("submit"));
        loginBtn.click();

        // Verify login success message
        String expectedText = "Congratulations";
        String pageSource = driver.getPageSource();

        if (pageSource.contains(expectedText)) {
            System.out.println("✅ Login test passed in Firefox!");
        } else {
            System.out.println("❌ Login test failed in Firefox!");
        }

        driver.quit();
    }
}
```

---

### Practical 9: Add Selenium WebDriver's into Java Build Path

**Description:** This practical demonstrates how to configure Selenium WebDriver JAR files in Eclipse's Java Build Path to enable Selenium functionality in your Java project.

#### Steps

1. Right-click on "newproject" and select **Properties**
2. On the Properties dialog, click on **Java Build Path**
3. Click on the **Libraries** tab
4. Click on **Add External JARs**
5. Navigate to the Selenium JAR files location and add all JAR files

---

### Practical 10: Record and Run Test Case – Login Page (Google Chrome)

**Description:** This practical demonstrates automated login testing using Selenium WebDriver with Google Chrome browser. It shows how to switch between different browser drivers while maintaining the same test logic.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        // Open demo login page
        driver.get("https://practicetestautomation.com/practice-test-login/");

        // Maximize browser
        driver.manage().window().maximize();

        // Enter username
        WebElement username = driver.findElement(By.id("username"));
        username.sendKeys("student");

        // Enter password
        WebElement password = driver.findElement(By.id("password"));
        password.sendKeys("Password123");

        // Click login button
        WebElement loginBtn = driver.findElement(By.id("submit"));
        loginBtn.click();

        // Verify login success message
        String expectedText = "Congratulations";
        String pageSource = driver.getPageSource();

        if (pageSource.contains(expectedText)) {
            System.out.println("✅ Login test passed in Chrome");
        } else {
            System.out.println("❌ Login test failed in Chrome!");
        }

        driver.quit();
    }
}
```

---

### Practical 11: Record and Run Test Cases on Registration Form

**Description:** This practical demonstrates how to automate testing of a registration/login form. It covers form field interactions, button clicks, and verification of successful form submission.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open Practice Test Automation Login page
        driver.get("https://practicetestautomation.com/practice-test-login/");
        driver.manage().window().maximize();

        // Fill in login credentials
        driver.findElement(By.id("username")).sendKeys("student");
        driver.findElement(By.id("password")).sendKeys("Password123");

        // Click the "Submit" button
        WebElement submitBtn = driver.findElement(By.id("submit"));
        submitBtn.click();

        // Wait for 2 seconds
        Thread.sleep(2000);

        // Check if login was successful
        String pageSource = driver.getPageSource();
        if (pageSource.contains("Logged In Successfully") || pageSource.contains("Welcome")) {
            System.out.println("✅ Login test passed successfully!");
        } else {
            System.out.println("❌ Login test failed!");
        }

        // Close the browser
        driver.quit();
    }
}
```

---

### Practical 12: Record and Run Test Cases to Check Element Validations

**Description:** This practical demonstrates how to test form validations using Selenium WebDriver. It includes test cases for missing fields and correct credentials to verify that the application properly validates user input.

#### Test Case 1: Without Entering Username

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open Facebook login page
        driver.get("https://www.facebook.com/");
        driver.manage().window().maximize();

        WebElement pwd = driver.findElement(By.name("pass"));
        pwd.sendKeys("123");

        // Click Login button
        WebElement loginBtn = driver.findElement(By.name("login"));
        loginBtn.click();

        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Optional: wait a few seconds to observe result
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Close browser
        driver.quit();
    }
}
```

#### Test Case 2: With Correct Credentials

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open Facebook login page
        driver.get("https://www.facebook.com/");
        driver.manage().window().maximize();

        // Enter username/email
        WebElement unm = driver.findElement(By.id("email"));
        unm.sendKeys("example@gmail.com");

        // Enter password
        WebElement pwd = driver.findElement(By.name("pass"));
        pwd.sendKeys("yourpassword");

        // Click Login button
        WebElement loginBtn = driver.findElement(By.name("login"));
        loginBtn.click();

        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Optional: wait a few seconds to observe result
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 13: Implement WebDrivers on Chrome and Firefox Browsers

**Description:** This practical demonstrates how to use Selenium WebDriver with multiple browsers (Chrome and Firefox) in a single test script. It shows how to initialize different browser drivers and perform the same test across browsers.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

public class newclass {
    public static void main(String[] args) {

        // ------------------ Chrome Browser ------------------
        // Set ChromeDriver path
        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver.exe");

        // Launch Chrome browser
        WebDriver chromeDriver = new ChromeDriver();

        // Open Facebook login page
        chromeDriver.get("https://www.facebook.com/");
        chromeDriver.manage().window().maximize();

        // Enter username/email
        WebElement chromeEmail = chromeDriver.findElement(By.id("email"));
        chromeEmail.sendKeys("test@gmail.com");

        // Enter password
        WebElement chromePassword = chromeDriver.findElement(By.name("pass"));
        chromePassword.sendKeys("123");

        // Click Login button
        WebElement chromeLogin = chromeDriver.findElement(By.name("login"));
        chromeLogin.click();

        // Wait a few seconds to observe
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Close Chrome browser
        chromeDriver.quit();

        // ------------------ Firefox Browser ------------------
        // Set GeckoDriver path
        System.setProperty("webdriver.gecko.driver", "path/to/geckodriver.exe");

        // Launch Firefox browser
        WebDriver firefoxDriver = new FirefoxDriver();

        // Open Facebook login page
        firefoxDriver.get("https://www.facebook.com/");
        firefoxDriver.manage().window().maximize();

        // Enter username/email
        WebElement firefoxEmail = firefoxDriver.findElement(By.id("email"));
        firefoxEmail.sendKeys("test@gmail.com");

        // Enter password
        WebElement firefoxPassword = firefoxDriver.findElement(By.name("pass"));
        firefoxPassword.sendKeys("123");

        // Click Login button
        WebElement firefoxLogin = firefoxDriver.findElement(By.name("login"));
        firefoxLogin.click();

        // Wait a few seconds to observe
        try {
            Thread.sleep(3000);
            System.out.println("Successfully Executed Chrome and Firefox Testing!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Close Firefox browser
        firefoxDriver.quit();
    }
}
```

---

### Practical 14: Implement Find Element Command Through Different Locators (ID, Name)

**Description:** This practical demonstrates how to locate web elements using different locator strategies in Selenium WebDriver. It covers finding elements by ID, Name, and CSS Selector, which are fundamental skills for web automation.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) {

        // Set ChromeDriver path
        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver.exe");

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open demo login page
        driver.get("https://the-internet.herokuapp.com/login");
        driver.manage().window().maximize();

        // ------------------ Using ID locator ------------------
        WebElement usernameField = driver.findElement(By.id("username"));
        usernameField.sendKeys("tomsmith");

        // ------------------ Using Name locator ------------------
        WebElement passwordField = driver.findElement(By.name("password"));
        passwordField.sendKeys("SuperSecretPassword!");

        // ------------------ Using CSS Selector for Login button ------------------
        WebElement loginBtn = driver.findElement(By.cssSelector("button.radius"));
        loginBtn.click();

        // Optional: wait a few seconds to observe result
        try {
            Thread.sleep(3000);
            System.out.println("Successfully Executed Testing by Element ID");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 15: Implement Browser Command and Navigation Commands

**Description:** This practical demonstrates Selenium WebDriver's browser commands and navigation methods. It covers navigating to URLs, going back/forward in browser history, refreshing the page, and closing the browser.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver.exe");
        WebDriver driver = new ChromeDriver();

        // Navigate to URL
        driver.navigate().to("https://www.google.com");

        driver.findElement(By.linkText("Images")).click();

        Thread.sleep(2000);

        // Navigate back
        driver.navigate().back();
        Thread.sleep(1000);
        System.out.println("Back done........");

        // Navigate forward
        driver.navigate().forward();
        Thread.sleep(1000);
        System.out.println("Forward done........");

        // Refresh page
        driver.navigate().refresh();
        Thread.sleep(1000);
        System.out.println("Refresh done........");

        // Close browser
        driver.close();
        System.out.println("Closed the Tab.....");
    }
}
```

---

### Practical 16: Demonstrate Handling Multiple Frames in Selenium

**Description:** This practical demonstrates how to handle iframes (inline frames) in Selenium WebDriver. It covers switching between frames, accessing elements within nested frames, and returning to the main page content.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) throws InterruptedException {

        // Set ChromeDriver path
        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver.exe");

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Maximize window
        driver.manage().window().maximize();

        // Open W3Schools page
        driver.get("https://www.w3schools.com/html/tryit.asp?filename=tryhtml_iframe_height_width");

        Thread.sleep(2000);

        // Switch to the first frame (outer frame)
        driver.switchTo().frame("iframeResult");
        System.out.println("Switched to outer frame");

        // Inside the outer frame, switch to the inner iframe
        WebElement innerFrame = driver.findElement(By.xpath("//iframe[@src='demo_iframe.htm']"));
        driver.switchTo().frame(innerFrame);
        System.out.println("Switched to inner frame");

        // Now we are inside the inner frame, we can access its elements
        WebElement heading = driver.findElement(By.xpath("//h1"));
        System.out.println("Inner frame heading: " + heading.getText());

        Thread.sleep(2000);

        // Switch back to parent frame (outer frame)
        driver.switchTo().parentFrame();
        System.out.println("Returned to outer frame");

        // Switch back to main page
        driver.switchTo().defaultContent();
        System.out.println("Returned to main page");

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 17: Demonstrate Synchronization in Selenium using Wait Commands

**Description:** This practical demonstrates synchronization techniques in Selenium WebDriver using Implicit Wait and Explicit Wait. These waits help handle dynamic web elements that may take time to load or become interactive.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

public class newclass {

    public static void main(String[] args) {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Maximize browser window
        driver.manage().window().maximize();

        // Open a demo website
        driver.get("https://www.facebook.com/");

        // --------- Implicit Wait ----------
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(30));
        System.out.println("Implicit Wait set for 10 seconds");

        // Find and enter email
        WebElement email = driver.findElement(By.id("email"));
        email.sendKeys("testuser@gmail.com");

        // --------- Explicit Wait ----------
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(40));

        // Wait until the password field is visible
        WebElement password = wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("pass")));
        password.sendKeys("123456");

        // Wait until the login button is clickable
        WebElement loginBtn = wait.until(ExpectedConditions.elementToBeClickable(By.name("login")));
        loginBtn.click();

        System.out.println("Login button clicked successfully!");

        // Close the browser
        driver.quit();
    }
}
```

---

### Practical 18: Demonstrate Different Types of Alerts

**Description:** This practical demonstrates how to handle different types of JavaScript alerts in Selenium WebDriver, including Simple Alerts, Confirmation Alerts, and Prompt Alerts. It covers accepting, dismissing, and entering text in alerts.

#### Code Example 1: Simple Alert Handling

```java
package newfilepack;

import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        System.setProperty("webdriver.chrome.driver", "path/to/chromedriver.exe");
        WebDriver driver = new ChromeDriver();

        driver.get("https://demo.guru99.com/test/delete_customer.php");

        driver.findElement(By.name("cusid")).sendKeys("30");
        driver.findElement(By.name("submit")).click();

        // Switching to Alert
        Alert alt = driver.switchTo().alert();

        // Capturing alert message
        String alertMessage = driver.switchTo().alert().getText();

        // Displaying alert message
        System.out.println(alertMessage);
        Thread.sleep(5000);

        // Accepting alert (Ok click)
        alt.accept();
    }
}
```

#### Code Example 2: Handling Multiple Alert Types

```java
package newfilepack;

import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome Browser
        WebDriver driver = new ChromeDriver();

        // Open demo alert website
        driver.get("https://demo.automationtesting.in/Alerts.html");
        driver.manage().window().maximize();

        // -------- SIMPLE ALERT --------
        driver.findElement(By.xpath("//button[@onclick='alertbox()']")).click();

        Alert simpleAlert = driver.switchTo().alert();
        System.out.println("Simple Alert Message: " + simpleAlert.getText());
        Thread.sleep(2000);
        simpleAlert.accept();
        System.out.println("Simple Alert accepted");

        // -------- CONFIRMATION ALERT --------
        driver.findElement(By.xpath("//a[text()='Alert with OK & Cancel ']")).click();
        driver.findElement(By.xpath("//button[@onclick='confirmbox()']")).click();

        Alert confirmAlert = driver.switchTo().alert();
        System.out.println("Confirmation Alert Message: " + confirmAlert.getText());
        Thread.sleep(2000);
        confirmAlert.dismiss();
        System.out.println("Confirmation Alert dismissed");

        // -------- PROMPT ALERT --------
        driver.findElement(By.xpath("//a[text()='Alert with Textbox ']")).click();
        driver.findElement(By.xpath("//button[@onclick='promptbox()']")).click();

        Alert promptAlert = driver.switchTo().alert();
        System.out.println("Prompt Alert Message: " + promptAlert.getText());
        promptAlert.sendKeys("Test User");
        Thread.sleep(2000);
        promptAlert.accept();
        System.out.println("Prompt Alert accepted after entering text");

        // Close Browser
        driver.quit();
    }
}
```

---

### Practical 19: Demonstrate Handling Drop Down

**Description:** This practical demonstrates how to handle dropdown/select elements in Selenium WebDriver using the Select class. It covers selecting options by visible text, index, and value attributes.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome Browser
        WebDriver driver = new ChromeDriver();

        // Open demo website
        driver.get("https://demo.automationtesting.in/Register.html");
        driver.manage().window().maximize();

        // Locate the dropdown element (Skills dropdown)
        WebElement skillsDropdown = driver.findElement(By.id("Skills"));

        // Create Select object
        Select select = new Select(skillsDropdown);

        // Select option by visible text
        select.selectByVisibleText("Android");
        System.out.println("Selected 'Android' from dropdown");

        Thread.sleep(2000);

        // Select option by index
        select.selectByIndex(5);
        System.out.println("Selected option by index 5");

        Thread.sleep(2000);

        // Select option by value
        select.selectByValue("Backup Management");
        System.out.println("Selected 'Backup Management' using value");

        // Close Browser
        driver.quit();
    }
}
```

---

### Practical 20: Demonstrate List Boxes

**Description:** This practical demonstrates how to handle multi-select list boxes in Selenium WebDriver. It covers selecting multiple options, checking if multi-selection is supported, and deselecting options.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome Browser
        WebDriver driver = new ChromeDriver();

        // Open demo list box page
        driver.get("https://demoqa.com/select-menu");
        driver.manage().window().maximize();

        // Locate the multi-select list box
        WebElement multiSelectBox = driver.findElement(By.id("cars"));

        // Create Select class object
        Select select = new Select(multiSelectBox);

        // Check if list box supports multiple selections
        if (select.isMultiple()) {
            System.out.println("The list box allows multiple selections.");

            // Select multiple options
            select.selectByVisibleText("Volvo");
            Thread.sleep(1000);
            select.selectByVisibleText("Saab");
            Thread.sleep(1000);
            select.selectByIndex(2); // Opel
            Thread.sleep(1000);
            select.selectByValue("audi");

            System.out.println("Multiple options selected.");

            // Deselect one option
            select.deselectByVisibleText("Saab");
            System.out.println("Deselected 'Saab' option.");

            // Deselect all options
            Thread.sleep(2000);
            select.deselectAll();
            System.out.println("All options deselected.");
        } else {
            System.out.println("The list box does not support multiple selections.");
        }

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 21: Demonstrate Command Button

**Description:** This practical demonstrates how to interact with different types of buttons in Selenium WebDriver using the Actions class. It covers single click, double click, and right-click (context click) operations.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.interactions.Actions;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome Browser
        WebDriver driver = new ChromeDriver();

        // Open demo page with button
        driver.get("https://demoqa.com/buttons");
        driver.manage().window().maximize();

        // Locate the buttons
        WebElement doubleClickBtn = driver.findElement(By.id("doubleClickBtn"));
        WebElement rightClickBtn = driver.findElement(By.id("rightClickBtn"));
        WebElement clickMeBtn = driver.findElement(By.xpath("//button[text()='Click Me']"));

        // Perform simple click
        clickMeBtn.click();
        System.out.println("Performed single click on 'Click Me' button");

        // Perform double click
        Actions actions = new Actions(driver);
        actions.doubleClick(doubleClickBtn).perform();
        System.out.println("Performed double click on 'Double Click Me' button");

        // Perform right click
        actions.contextClick(rightClickBtn).perform();
        System.out.println("Performed right click on 'Right Click Me' button");

        // Wait for few seconds
        Thread.sleep(2000);

        // Close Browser
        driver.quit();
    }
}
```

---

### Practical 22: Demonstrate Radio Buttons and Text Boxes

**Description:** This practical demonstrates how to interact with radio buttons and text boxes in Selenium WebDriver. It covers entering text in input fields and selecting radio button options.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome Browser
        WebDriver driver = new ChromeDriver();

        // Open demo website
        driver.get("https://demoqa.com/automation-practice-form");
        driver.manage().window().maximize();

        // -------- TEXT BOXES --------
        WebElement firstName = driver.findElement(By.id("firstName"));
        WebElement lastName = driver.findElement(By.id("lastName"));
        WebElement email = driver.findElement(By.id("userEmail"));

        firstName.sendKeys("Eren");
        lastName.sendKeys("Yeager");
        email.sendKeys("eren@example.com");

        System.out.println("Text boxes filled successfully.");

        // -------- RADIO BUTTONS --------
        WebElement maleRadio = driver.findElement(By.xpath("//label[@for='gender-radio-1']"));
        maleRadio.click();

        System.out.println("Male radio button selected.");

        // Verify selection
        WebElement maleInput = driver.findElement(By.id("gender-radio-1"));
        if (maleInput.isSelected()) {
            System.out.println("Radio button selection confirmed.");
        } else {
            System.out.println("Radio button not selected.");
        }

        // Wait for a few seconds
        Thread.sleep(2000);

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 23: Waits Command in Selenium

**Description:** This practical provides a comprehensive demonstration of Selenium WebDriver's wait mechanisms. It covers Implicit Wait for global timeout settings and Explicit Wait for waiting on specific conditions.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

public class newclass {
    public static void main(String[] args) {

        // Launch browser
        WebDriver driver = new ChromeDriver();

        // 1️⃣ Implicit Wait — applicable for all elements
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

        // Open demo website
        driver.get("https://the-internet.herokuapp.com/dynamic_loading/2");
        driver.manage().window().maximize();

        // Click on "Start" button to load hidden element
        WebElement startButton = driver.findElement(By.xpath("//div[@id='start']/button"));
        startButton.click();

        // 2️⃣ Explicit Wait — wait until element is visible
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
        WebElement message = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.xpath("//div[@id='finish']/h4"))
        );

        // Print the message after wait
        System.out.println("Message Displayed: " + message.getText());

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 24: Demonstrate Action Class in Selenium

**Description:** This practical demonstrates the Actions class in Selenium WebDriver for performing advanced user interactions. It covers mouse actions like single click, double click, and right-click (context click).

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.interactions.Actions;

public class newclass {

    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open demo website
        driver.get("https://demoqa.com/buttons");
        driver.manage().window().maximize();

        // Create Actions class object
        Actions actions = new Actions(driver);

        // -------- SINGLE CLICK --------
        WebElement clickMeButton = driver.findElement(By.xpath("//button[text()='Click Me']"));
        actions.click(clickMeButton).perform();
        System.out.println("Performed single click on 'Click Me' button");

        Thread.sleep(1000);

        // -------- DOUBLE CLICK --------
        WebElement doubleClickBtn = driver.findElement(By.id("doubleClickBtn"));
        actions.doubleClick(doubleClickBtn).perform();
        System.out.println("Performed double click on 'Double Click Me' button");

        Thread.sleep(1000);

        // -------- RIGHT CLICK / CONTEXT CLICK --------
        WebElement rightClickBtn = driver.findElement(By.id("rightClickBtn"));
        actions.contextClick(rightClickBtn).perform();
        System.out.println("Performed right click on 'Right Click Me' button");

        Thread.sleep(1000);

        // Close browser
        driver.quit();
    }
}
```

---

### Practical 25: Installation of TestNG, Running TestNG, and TestNG Annotations

**Description:** This practical covers TestNG (Test Next Generation) framework installation and usage. TestNG is an automation testing framework inspired by JUnit that uses annotations (@) and overcomes JUnit's disadvantages. It covers various annotations like @BeforeSuite, @BeforeClass, @BeforeMethod, @Test, @AfterMethod, @AfterClass, and @AfterSuite.

#### Installation Steps

1. Open Eclipse IDE
2. Go to **Help > Eclipse Marketplace**
3. Search for "TestNG"
4. Click Install and accept the license agreement
5. Wait for installation to complete
6. Restart Eclipse
7. Verify by going to **Window > Show View > Java**

#### Creating TestNG Project

1. Create a Java Project named "TestNG"
2. Go to **Configure Build Path** and add the TestNG Library
3. Add all Selenium JAR files
4. Right-click on src folder > **New > Others > TestNG > TestNG Class**

#### Code

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.annotations.AfterClass;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterSuite;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.BeforeSuite;
import org.testng.annotations.Test;

public class NewTest {

    WebDriver driver;

    @BeforeSuite
    public void beforeSuite() {
        System.out.println("Before Suite: Set up system properties for ChromeDriver");
    }

    @BeforeClass
    public void beforeClass() {
        System.out.println("Before Class: Launching Chrome Browser");
        driver = new ChromeDriver();
        driver.manage().window().maximize();
    }

    @BeforeMethod
    public void beforeMethod() {
        System.out.println("Before Method: Opening the website");
        driver.get("https://www.google.com");
    }

    @Test
    public void testGoogleTitle() {
        System.out.println("Test 1: Verifying Google Title");
        String title = driver.getTitle();
        System.out.println("Page Title is: " + title);
    }

    @Test
    public void testGoogleURL() {
        System.out.println("Test 2: Verifying Google URL");
        String url = driver.getCurrentUrl();
        System.out.println("Current URL is: " + url);
    }

    @AfterMethod
    public void afterMethod() {
        System.out.println("After Method: Test completed");
    }

    @AfterClass
    public void afterClass() {
        System.out.println("After Class: Closing Browser");
        driver.quit();
    }

    @AfterSuite
    public void afterSuite() {
        System.out.println("After Suite: Cleaning up test data");
    }
}
```

---

### Practical 26: Implementation of Data Driven Framework

**Description:** This practical demonstrates the Data Driven Testing approach using TestNG's @DataProvider annotation. Data Driven Testing allows running the same test with multiple sets of data, making tests more comprehensive and maintainable.

#### Code

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class NewTest {

    @Test(dataProvider = "loginData")
    public void loginTest(String username, String password) {

        // Create instance of Firefox browser
        WebDriver driver = new FirefoxDriver();

        // Load demo site
        driver.get("https://demo.guru99.com/test/newtours/");

        // Locate username field
        WebElement user = driver.findElement(By.name("userName"));
        user.sendKeys(username);

        // Locate password field
        WebElement passwrd = driver.findElement(By.name("password"));
        passwrd.sendKeys(password);

        // Click on Submit button
        WebElement submit_btn = driver.findElement(By.name("submit"));
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        submit_btn.click();

        // Validate login
        String expectedTitle = "Login: Mercury Tours";
        String actualTitle = driver.getTitle();

        System.out.println("Page Title is: " + actualTitle);

        if (actualTitle.equals(expectedTitle)) {
            System.out.println("Login Test Passed for user: " + username);
        } else {
            System.out.println("Login Test Failed for user: " + username);
        }

        // Close browser
        driver.quit();
    }

    // --- DataProvider Section ---
    @DataProvider(name = "loginData")
    public Object[][] getData() {
        // Static data for two test runs (can be replaced with Excel/CSV)
        return new Object[][] {
            {"mercury", "mercury"},
            {"tutorial", "tutorial"}
        };
    }
}
```

---

### Practical 27: Demonstrate Validation Testing

**Description:** This practical demonstrates validation testing in Selenium WebDriver. It covers testing form validations by submitting forms with missing or invalid data and verifying that appropriate error messages are displayed.

#### Code

```java
package newfilepack;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class newclass {
    public static void main(String[] args) throws InterruptedException {

        // Launch Chrome browser
        WebDriver driver = new ChromeDriver();

        // Open a demo registration page
        driver.get("https://practicetestautomation.com/practice-test-login/");
        driver.manage().window().maximize();

        // Leave fields blank and click login
        WebElement loginButton = driver.findElement(By.id("submit"));
        loginButton.click();

        // Wait for a second to load error message
        Thread.sleep(2000);

        // Capture validation message (if any)
        WebElement errorMsg = driver.findElement(By.id("error"));
        String message = errorMsg.getText();

        // Print validation message
        System.out.println("Validation Message: " + message);

        // Check if validation appeared
        if (message.contains("Your username is invalid") || message.contains("required")) {
            System.out.println("Field validation test passed!");
        } else {
            System.out.println("Field validation test failed!");
        }
        Thread.sleep(3000);

        // Close browser
        driver.quit();
    }
}
```

---

## License

This project is for educational purposes as part of the Software Testing and Quality Assurance course.
