# Template Editor

## Overview
The template editor is a tool available to trainers that allows them to define curriculum templates of different types, each of which contain a list of versions. Elsewhere in the application, these templates can be applied to batches to add subtopics to certain dates. Each template type (e.g.) java can have a singular master version. From the set of templates, a displayed curriculum can be loaded for viewing **ONLY**. The displayed curriculum can be used to create the next version of a template type. Additionally, the user can create new curriculum types entirely. The user can add and remove weeks and subtopics to and from the displayed curriculum. Once the user saves the template, **it cannot be modified**.

The front end of this feature is created using AngularJS, Javascript, HTML 5, CSS 3, Bootstrap 4, Angular Drag and drop lists library, and interacts with the restful API defined within the BAM application to consume and persist data. It uses a single html page and a single controller to manipulate this page. For styling, these is also a single css page, but some css is inherited from other css files. At a high level, The controller primarily manipulates JSON objects. 

### Major variables part of the controller scope
* **$scope.curricula** - array containing all of the templates and their relevant information. meta data of each template is requested on page load, week information is requested upon selecting the version.
* **$scope.template** - object containing a reference to the user selected template version. This can likely be refactored out of the code, was useful in a previous implementation of this feature, but now is mainly a redundant transient link from $scope.displayedCurriculum to the $scope.curricula array
* **$scope.displayedCurriculum** - holds a **copy** (not a reference) of the object contained in $scope.template object. As it's name implies, it's loaded in the middle view by angularJS. 
* **$scope.topics** - array of topics displayed on the right side of the feature each of which contain subtopics that can be dragged into the displayed curriculum if it is editable.
* **$scope.topicColors** - array of objects each of which contain a name and random hexcode which is used to color the topic bars on each week of the displayed curriculum.
* **$scope.weekDays** - constant array defining valid days of a week (mon-fri) used by each week in the displayed curriculum
* **$scope.filteredTopics** - variable shared by both the topic and subtopic search bars that is used to filter the topic pool
* **$scope.isEditable** - boolean used to flag whether or not the template currently loaded in the displayed curriculum is editable. Will be checked in the html to conditionally disable certain buttons and drag and drop.

## Templates
All templates are contained within a single JSON object

## Displayed Curriculum

## Topic Pool