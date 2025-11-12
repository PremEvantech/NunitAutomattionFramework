# Selenium webdriver in C# with Page Object Model design pattern

This framework is implemented for web-based automation projects and developed using a selenium tool and page object model design pattern. It can be used as a template for selenium projects and flexibility to change the code per the project requirements.
It supports chrome, firefox, and IE browser for local environment testing. Also, it supports parallel execution with proper report generation.
* Note: It can run on the Cloud (Remote) also like the Browser stack etc. Browser stack code is integrated.

# Pre-requisites
* Windows OS
* Visual Studio

# Get Started
Git clone URL

# Installation

1. Visual Studio
2. Start Visual Studio0
3.  Click on File>>Open>> Project / SolutionNavigate to the project folder and select "NUnitAutomationFramework.sln"
                    Or 
Navigate to the project folder and click on "NUnitAutomationFramework.sln"

# Configuration setup required:
In folder structure, open app.config file, pass the browser, and run environment details.
* Browser: On which Browser do you want to execute selenium scripts
* Environment: In which Environment do you want to run your test case. Ex: QA, UAT or PROD

In folder structure, Navigate to the Resource folder and open the #Environment.json file. Here you need to add a Website URL based on the Environments

# How to execute the TestCase 
* Set the "RunEnvironment" value in app.config file. Ex: Local or Remote.
* Under the menu click on Build> Build Solutionb. Once the solution is built successfully. Under the menu click on View >> Test Explorer
Here you can see the list of test cases.Expand the project tree and right click on the test method and run it.

* To Execute code through Terminal, Navigate to Menu View>> Terminal
1. Navigate to project folder. Ex: cd NUnitAutomationFramework.csproj
2. Run following command, dotnet test NUnitAutomationFramework.csproj 
It will execute testcase in parllel method.


# Report
An extent report is used to generate the report. Once execution is completed, navigate to the Reports folder, right-click on ExtendReportDate.html file and open it with the respective system browser.





