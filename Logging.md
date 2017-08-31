## Logging Tool: Log4j 2

The [Logger Class](https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/java/com/bam/logging/LoggerClass.java) uses @AspectJ for aspects because its easier to understand and to conform with other annotation driven configurations in the project. It uses Log4j's Root Logger because the only goal of the Logger Class is to pass information to Splunk for management. By convention, separate loggers are only used if certain data needs to be handled differently.

**Log4j 2 Dependencies:**
```
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
</dependency>
```


**@AspectJ Dependencies:**
```
<!-- https://mvnrepository.com/artifact/org.aspectj/aspectjtools -->
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjtools</artifactId>
</dependency>
<!-- https://mvnrepository.com/artifact/org.aspectj/aspectjrt -->
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjrt</artifactId>
</dependency>
<!-- https://mvnrepository.com/artifact/org.aspectj/aspectjweaver -->
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
</dependency>
```


**Where to find the Log File:**  
_On Local:_ located in C:\log4j_logs  
_On EC2:_ located in {TOMCAT-HOME}\bin\log4j_logs

**References:**  
https://logging.apache.org/log4j/2.x/  
https://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html


***


## Log Management Tool: Splunk

https://www.splunk.com/

Splunk uses 2 different strategies: Cloud vs Enterprise. This project currently uses the Splunk Cloud approach since it allows for a free trial and requires less upkeep on our side. Along side using the cloud approach, there are also 2 different methods of logging data: Forwarders vs HTTP Events. Keeping up with the mindset of minimal installation and upkeep, this project currently uses Splunk Logging to intercept logs from Log4j and send them via HTTP request as events to Splunk HTTP Event Collectors using a token system for validation instead of a username and password. Splunk receives data in JSON form, so it is necessary to use a JSON library in Java to package logs before being sent. The library recommended from examples online is JSON-simple, although the project currently uses Jackson elsewhere and this maybe more appropriate for sending large log files.

**Splunk Repositories:**
```
<repositories>
    <repository>
        <id>splunk-artifactory</id>
        <name>Splunk Releases</name>
        <url>http://splunk.artifactoryonline.com/splunk/ext-releases-local</url>
    </repository>
</repositories>
```

**Splunk Dependencies:**
```
<dependency>
    <groupId>com.splunk</groupId>
    <artifactId>splunk</artifactId>
</dependency>
```


**Splunk Logging Dependencies:**
```
<dependency>
    <groupId>com.splunk.logging</groupId>
    <artifactId>splunk-library-javalogging</artifactId>
    <version>1.5.0</version>
</dependency>
```


**References:**  
https://www.splunk.com/en_us/products/pricing.html