# We are using JUnit as our unit testing tool.
* Step 1: Download JUnit Archive Download a JUnit jar based on the operating system you have on your system.

* Step 2: Set Eclipse Environment Open eclipse → right click on project and click on property > Build Path > Configure Build Path and add the junit-4.10.jar in the libraries using the button Add External Jar. We assume that your Eclipse has inbuilt JUnit plugin. If it is not available in C:>eclipse\plugins directory, then you can download it from JUnit Plugin. Unzip the downloaded zip file in the plugin folder of the Eclipse. Finally restart Eclipse.

* Step 3: Verify JUnit installation in Eclipse Create a project for example, TestJunit in Eclipse at any location. Then create a class MessageUtil to test in the project. Create a test class TestJunit in the project. Finally, right click the program and run as JUnit to verify the output of the program. Verify the result.
## Advantages:
1. Enables writing test cases while developing the software that helps test early and detect issues.

2. Ensure the functionality is performing as expected every time the code is modified by the use of repeatable automated test cases.

3. Supported by all IDE including Eclipse, Netbeans, RAD etc.

4. Integrates with Ant and Maven(CI) that enables execuition of test suites or test cases as part of the build process, capturing test result and reporting.

5. Accurate and efficient testing process.
## Disadvantages:
1. It cannot do dependency testing as opposed to TestNG framework.

2. It's not suitable for higher level testing i.e. for large test suites.

3. Group testing cannot be done in JUnit.

4. Can't create HTML reports of test cases.
