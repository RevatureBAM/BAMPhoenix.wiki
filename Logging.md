## Logging Tool: Log4j 2

The [Logger Class](https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/java/com/bam/logging/LoggerClass.java) uses @AspectJ for aspects because its easier to understand and to conform with other annotation driven configurations in the project. It uses Log4j's Root Logger because the only goal of the Logger Class is to pass information to Splunk for management. By convention, separate loggers are only used if certain data needs to handled differently.

**Maven Dependencies:**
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

**References:**  
https://logging.apache.org/log4j/2.x/  
https://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html


***


## Log Management Tool: Splunk

https://www.splunk.com/