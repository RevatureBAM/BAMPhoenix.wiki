We implemented SonarQube which is essentially a code analysis tool to track code smells, Bugs, Vulnerabilities, Code coverage and duplications. These terms are defined below. 
 
   Bugs: Bugs are basically issues that can cause the program to crash.

   Vulnerabilities: Issues that are exploitable by outside individuals and cause security threats

   Code Smells: Confusing or just poorly written code, Basically code smells should be handled last because even if there 
   are code smells it wont break the application 


SonarQube itself is pretty straight forward but in order to track code coverage we had to implement Jacoco which is a code coverage library that allow SonarQube to ensure code coverage is tracked properly otherwise code coverage will not change. Also SonarQube currently will say that there are 2 projects analysed one is the application on the Production server and the other is on our Dev UAT server.

Some things you want to know when dealing with Bugs and Code Smells:

1) DO NOT USE UNDERSCORES EVER. SonarQube will mark any field or variable name with an underscore as a code smell also for 
   camel case field names follow the example below:

         Correct: fieldName
         Wrong: FieldName
         Super Wrong: Field_Name

   Do not capitalize the first part only the second part

2) To suppress an issue comment //NOSONAR at the END of the issue line. Example below:

   for(int i=0;i>10;i++)//NOSONAR

   If you see this in the code we are suppressing issues that we just did not want to fix. You can also mark issues as 
   False Positives directly in the GUI if you are given admin privileges just ask your trainer and he should be able to 
   help.   

3) NEVER EVER THROW A GENERIC EXCEPTION. Define and throw custom exceptions if you just throw a Generic Exception it is 
   marked as a vulnerability also log these exceptions using the logger do not use printstacktrace this is also a 
   vulnerability.

4) Keep constructor parameters under 7 if you have constructors over 7 parameters long it's a code smell. Also if there 
   are any no-args constructors be sure to comment some thing inside of the constructor if you don't SonarQube marks it a 
   bug

            Ex:
              pubilc Whatever(){
              //Empty Because NoArgs
               }

5) Code coverage will go down if you add features or any other code without test cases. So as a rule of thumb your 
   developers need to write test cases for any code you write.

6) NEVER EVER USE SYSOUT STATEMENTS EVER. Seriously when you inherit this project your trainer will probably stay this but 
   it also will be marked as a bug in SonarQube.

7) The quality gate on SonarQube currently states that it is failing because the code coverage needs to be over 80%.
 

  




  



