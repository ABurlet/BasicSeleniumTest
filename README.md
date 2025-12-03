# BasicSeleniumTest

This script works by:
-Initializing ChromeDriver using Selenium WebDriver.
-Opening a chrome browser and navigating to https://www.wikipedia.org/.
-Reading the page title and checking that it contains the word "Wikipedia".
-Printing whether the title validation passed or failed.
-Taking a screenshot of the homepage and saving it as homepage.png in the directory.
-Closing the browser at the end of the run.



Challenges I faced
Setting up Java, Maven, and Selenium in VS Code as I had to research and toggle settings on my computer for integration.
Configuring the correct ChromeDriver path.
Figuring out how to take, save and locate a screenshot using TakesScreenshot.




**Basic Selenium Test**

This project is a simple Selenium WebDriver script written using Java to validate basic web page functionality using Wikipedia.

**What the script does**
- Opens a Chrome browser using Selenium WebDriver.
- Navigates to https://www.wikipedia.org/.
- Validates that the page title contains "Wikipedia".
- Takes a screenshot of the homepage and saves it as homepage.png.
- Closes the browser.

**How to run it**
1 Install Java, Maven, and Chrome.
2 Clone this repository.
3 Update the webdriver.chrome.driver path in BasicSeleniumTest.java to point to your local chromedriver executable file
4 In the project folder, run the script using VS Code
5 Open BasicSeleniumTest.java
6 Click Run next to the main method or right click on the test script and select Run Java from the menu.

After running, you should see:
-A chrome window open and navigate to Wikipedia.
-Console output showing whether the title validation passed.
-A file named homepage.png created in the project folder.
