We implemented SonarQube which is essentially a code analysis tool to track code smells, Bugs, Vulnerabilities, Code coverage and duplications.
SonarQube itself is pretty straight forward but in order to track code coverage we had to implement Jacoco which is a code coverage library that allow SonarQube to ensure code coverage is tracked properly otherwise code coverage will not change.

Some things you want to know when dealing with Bugs and Code Smells:

1) DO NOT USE UNDERSCORES EVER. SonarQube will mark any field or variable name with an underscore as a code smell also for 
   camel case field names follow the example below:

         Correct: fieldName
         Wrong: FieldName
         Super Wrong: Field_Name

   Do not capitalize the first part only the second part

2) To suppress an issue comment //NOSONAR at the END of the issue line. Example below:

   for(int i=0;i>10;i++)//NOSONAR

   If you see this in the code we are suppressing issues that we just did not want to fix. 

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

  




  



