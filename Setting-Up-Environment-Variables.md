**Author: Jonathan Layssard**
System Environment Variables:

**Local Machine: **
Set Up environment variables on local machine by typing "Edit the System Environment Variables" or locate where ever you need to set these variables on your personal machine.
-Select Environment Variables
Below System Variables, Select New ->
What you will need for connection:
DB_URL: (URL INFO)
DB_PASSWORD: (PASSWORD)1. 
DB_USERNAME: (USERNAME)
Naming is Case Sensitive when referring to the System Environment Variables inside of beans.xml file

i.e (Example on using local host environment Variables down below)
`<bean id="myDataSource" name="myDataSource"`
		`class="org.apache.commons.dbcp2.BasicDataSource">	`
`<property name="driverClassName" value="oracle.jdbc.driver.OracleDriver"></property>`
		`<property name="url" value="#{systemEnvironment['DB_URL']}"></property>`
		`<property name="username" value="#{systemEnvironment['DB_USERNAME']}"></property>`
		`<property name="password" value="#{systemEnvironment['DB_PASSWORD']}"></property>`
`</bean>`

**Setting Environment Variables on EC2 using Putty:**
Locate you ETC directory on your ssh
`**cd /etc**`
While you are located in the ETC directory you will be declaring your system environment variables inside the "environment" file.

To edit this file use:` **sudo vi environment**`
Go in to insert mode and declare system environment variables:

* #This file is manually setting the configuration file to connect to the database via environment variable!
* export DB_URL=jdbc:oracle:thin:@bamdev.cvoui7q38caj.us-east-2.rds.amazonaws.com:1521:orcl
* export DB_USERNAME=bamdevuser
* export DB_PASSWORD=revabam2017

Once these changes are inserted in be sure to exit the file from VI while saving the changes as well.
After environment variables are setup in the environment file, change to the profile.d/ directory located inside the /etc

repeat the following steps inside this directory.
use: sudo vi environment
and repeat steps listed above as far as setting environment variables goes.

After that step is complete, make sure you reset your EC2 on putty by shutting down tomcat, and turning it back on. 
Exit your putty session and re-enter the session to verify variables have been saved and set up properly.

To check use **set** command to list all environment Variables are set up properly, and if they are not preset, then repeat the steps again listed above and retry again. 

**Disclaimer**
(sometimes changes will not be saved and you may have to set them multiple times)




