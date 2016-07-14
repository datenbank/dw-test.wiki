# Introduction
The Data Warehouse Test Toolkit enables you to test your data and ETL rutines in a structured manner. By compareing two queries (source and target) a test case is executed and differences are reported. The build in scripting functionality helps you to automate the task of writing trivial test cases. Also common test case scenarios are provided to get started, and autogenerate test cases for your setup.

Requirements:
* Java
* JDBC drivers of choice (jtds and oracle included in build)

The Toolkit is written Groovy, hence is able to run on any Java platform and connect to databases supported by JDBC.

Build with Gradle:   

     >gradlew fatJar

Run the application, and display the usage options:
  
    >test.bat -h

Or equalivant:

    >java -jar ./build/lib/dw-test.jar -h



