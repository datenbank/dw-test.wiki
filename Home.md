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


# Configure

The conf.txt file let you setup connections, and driver to source and target databases. Also the model name can be setup. The file holds information about tables, columns and mapping between source and target in your environment. This is used to generate test cases through the scripts placed in the Script folder. Some common test cases are all ready provided for you, but you can ude this facility to implement your own tests. The path is a reference to the install directory.

    path=C:/Users/kha/Desktop/dw-test/
    model=model.csv
    source=jdbc:jtds:sqlserver://localhost:1433/databaseName;instance=MSSQL2014;user=test;password=testtest
    target=jdbc:jtds:sqlserver://localhost:1433/databaseName;instance=MSSQL2014;user=test;password=testtest
    sourceDriver=net.sourceforge.jtds.jdbc.Driver
    targetDriver=net.sourceforge.jtds.jdbc.Driver


# Test Cases
## Queries
## Hooks
## Static Test Data

# Scripts
    

