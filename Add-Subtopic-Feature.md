# Overview

The Add Subtopic feature is a newly implemented feature in BAM. With this feature, the trainer could add a subtopic to a particular date on the calendar and persist that change to the database. 

# Potential Fixes

Due to the implementation of the Add Subtopic feature, there appears to be duplicate subtopics like in the dropdown menu. This is occurring due to the fact that the topics and subtopics are being pulled from the batch. So if a subtopic is scheduled on to different days on the calendar, that same subtopic will appear in the drop-down as many times as it appears on the calendar.

To potentially fix this issue, there may need to be a way to decouple the subtopics from the calendar so that they do not appear multiple times when they are pulled.