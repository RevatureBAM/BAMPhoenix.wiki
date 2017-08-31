# DBMS Scheduler  
 * This scheduler runs in the Oracle DB daily to mark subtopics as missed if it is in the past, or mark subtopics as planned in the future if they are missed.  
 * The stored procedure ` missed_subtopics ` handles this logic.  
```
CREATE OR REPLACE PROCEDURE missed_subtopics
IS
BEGIN
  UPDATE SUBTOPIC
  SET SUBTOPIC_STATUS_ID = 4
  WHERE SUBTOPIC_STATUS_ID = 1 AND trunc(SUBTOPIC_DATE) < trunc(SYSTIMESTAMP);
  
  UPDATE SUBTOPIC
  SET SUBTOPIC_STATUS_ID = 1
  WHERE SUBTOPIC_STATUS_ID = 4 AND trunc(SUBTOPIC_DATE) > trunc(SYSTIMESTAMP);
  COMMIT;
END;
```  

```
BEGIN
DBMS_SCHEDULER.CREATE_JOB(job_name => 'missed_subTopic_job', 
                          job_type => 'PLSQL_BLOCK', 
                          JOB_ACTION => 'BEGIN missed_subtopics(); END;', 
                          start_date => SYSTIMESTAMP, 
                          repeat_interval => 'freq = daily', 
                          end_date => NULL, 
                          enabled => TRUE);
END;
```