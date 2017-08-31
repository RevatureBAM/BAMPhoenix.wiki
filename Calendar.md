# BAMPhoenix Calendar Documentation
***
* <a href="#overview">Overview</a>
* <a href="#monthweekday-views">Month/Week/Day Views</a>
* <a href="#legend">Legend</a>
* <a href="#search-bar">Search Bar</a>
* <a href="#add-subtopics">Add Subtopics</a>
* <a href="#potential-fixesadditions">Potential Fixes/Additions</a>
* <a href="#references">References</a>
***
<h1>Overview</h1>  

The BAMPhoenix Calendar is the meat and potatoes of this application. It is the section that Associates will look at the most and the section that Trainers will be doing the most editing. Utilizing the FullCalendar API, AngularJS, and MomentJS, the BAMPhoenix Calendar has a very comprehensive set of functionalities, yet it is very simple to read, navigate, and edit.

***
<h1>Month/Week/Day Views</h1>

There are multiple views for displaying the calendar to make it easy for users to see just what they want to: 
* The default view is the month view to let the user see the month at a glance. By default, the month view displays at most five subtopics in a single day to prevent too many subtopics being displayed in the month view in a cluttered manner. Any day with more than 5 subtopics can display all the subtopics for that day by hitting the "+X more" button. 
* The second view is the week view, which displays a week at a glance. It displays all of the subtopics for the week on their corresponding days and it does not limit how many subtopics are displayed on any day. 
* The final view is the day view, which displays all the subtopics for a single day. 

The user can swap between the views by using the month, week, and day buttons in the center of the header for the calendar. 
On the month view, the user can skip to a specific week view by clicking the Week Number on the left side of each week, indicated by a small black box with the corresponding Week number. The week number displays what Batch Week it is. Lastly, on either the month view or the week view, the user can click on the day number to go to the matching day view. 

***
<h1>Legend</h1>

At the right of the Trainers' Calendars, there is a legend that has four colors, representing a different status for a subtopic on the Calendar:
* Blue: "Planned"
* Green: "Completed"
* Red: "Cancelled"
* Yellow: "Missed"

***
<h1>Search Bar</h1>

On the right side of the Calendar, is a search bar, which can be used to jump to a specific date in the calendar. The user can either write in the specific date in MM/DD/YYYY format, or they can click an arrow on the right side of the inside of the search bar to display a mini calendar which makes it easier to choose a specific day. After the user chooses a day, they can hit the search button to change the calendar to the day the user inputted, keeping in the same view the user was already in. So if in a month, week, or day view, it jumps to the corresponding inputted month, week, or day view.

***
<h1>Add Subtopics</h1>
The Add Subtopic feature is a newly implemented feature in BAM. With this feature, the trainer could add a subtopic to a particular date on the calendar and persist that change to the database. When the subtopic is added to the calendar, there will be a message that confirms that subtopic has been added to the calendar. 


***
<h1>Potential Fixes/Additions</h1>

* Implementing the Legend for the associate calendar, so the associate can know what the different colors mean.
* Adding a time to subtopics so the calendar could have more of an ordering (would mean the trainer would have to be able to change the time for subtopics)
* If subtopics get times, would probably want to swap the basicWeek and basicDay views to agendaWeek and agendaDay.
* Preventing the trainer from moving subtopics to weekends or outside the batch period.
* Giving the trainer an option to remove subtopics from the calendar, useful for when planning out the batch.
* Fix the time zone problems with Subtopics. A subtopic can occasionally display the wrong day, even though it is properly persisted in the database. (This may be due to the inconsistencies between time of the client, server, and database.)
* Due to the implementation of the Add Subtopic feature, there appears to be duplicate subtopics like in the dropdown menu. This is occurring due to the fact that the topics and subtopics are being pulled from the batch. So if a subtopic is scheduled on to different days on the calendar, that same subtopic will appear in the drop-down as many times as it appears on the calendar.

***
<h1>References</h1>

[FullCalender API](https://fullcalendar.io/docs/)

[Java Calendar Controller in GitHub](https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/java/com/bam/controller/CalendarController.java)

[JavaScript Calendar Contoller in GitHub](https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/webapp/static/controller/calendarController.js)

[HTML Calendar in GitHub](https://github.com/RevatureBAM/BAMPhoenix/blob/master/BAM/src/main/webapp/static/pages/calendar.html)
