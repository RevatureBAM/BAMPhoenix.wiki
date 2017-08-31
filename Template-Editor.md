# Template Editor
[User Tutorial Video](https://www.youtube.com/watch?v=ki0WGB66b8w)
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

The curricula object contains an array of objects of this format
<code>
{
    type: type,
    versions: [
        {
            meta:{
                curriculumId: _int_
                curriculumModifier: _null_,
                curriculumName: _string_,
                curriculumNumberOfWeeks: _int_,
                curriculumVersion: _int_,
                curriculumCreator: SessionService.get("currentUser"),
                curriculumdateCreated: _String_ (mm/dd/yy - $scope.getDate()), 
                isMaster: _int_ (0 or 1)
            },
            weeks:[]
        }
    ]
}
</code>
both template and displayedCurriculum hold objects formatted as objects of the type found in the about versions array:
<code>
    {
        meta:{
            curriculumId: _int_,
            curriculumModifier: _null_,
            curriculumName: _string_,
            curriculumNumberOfWeeks: _int_,
            curriculumVersion: _int_,
            curriculumCreator: SessionService.get("currentUser"),
            curriculumdateCreated: _String_ (mm/dd/yy - $scope.getDate()), 
            isMaster: _int_ (0 or 1)
            },
        weeks:[]
    }
</code>

## BAM RESTful API usage

### rest/api/v1/Curriculum/Schedule
used to retrieve a specific curriculum version.
* **method:** GET
* **parameter:** _int_ curriculumId

### rest/api/v1/Curriculum/MakeMaster
Used to change a specific curriculum version to it's type's master version
* **method:** GET
* **parameter:** _int_ curriculumId

### rest/api/v1/Curriculum/AddCurriculum
Used to persist a curriculum version to the system
* **method:** POST
* **headers:**
   'Content-Type': 'application/json', 
   'Accept': 'application/json
* **parameter:** JSON 

curriculum {

   meta: {},

   weeks []

}

### rest/api/v1/Curriculum/All
Used to retrieve the array of all all curriculum versions **with only its meta data, not weeks**
* **method:** GET

### rest/api/v1/Curriculum/TopicPool
Used to get the array of topics which contain subtopics to populate the topic pool
* **method:** GET

### rest/api/v1/Subtopic/Add
Used to persist a subtopic to the system
* **method:** GET
* **parameters:** 
   * _String_ subtopicName
   * _int_ topicId
   * _int_ typeId

### rest/api/v1/Topic/Add
Used to persist a topic to the system
* **method:** POST
* **parameter:** _String_ name

## Known Issues

### Topic pool persistence

There is a problem when trying to add new topics or subtopics to the topic pool. The data appears to be persisting, however it is either added to the database incorrectly or there is a problem with how it's being formatted on the front end. This may be database sequence related, as topic and subtopic population rely directly on the primary keys being contiguous. In the past when we encountered this bug, regenerating the curriculum related sequences at the correct start indices solved this issue, however this appears to have stopped fixing this issue.

### New Curriculum Type not displaying after adding an new version to an existing template type

After adding a new curriculum version and saving it, if you try to add a new curriculum type, after submitting the model it will not show it in the displayed curriculum view. This is likely due to the $scope.displayedCurriculum or $template objects being set to null, and then the modal submission trying to access and save values to subobjects within one of those objects (eg $scope.displayedCurriculum.meta.curriculumName = "foo"; not being able to find the meta object because it was cleared in a previous method somewhere (likely when clearing the object after saving a new version of an existing curriculum))

### Week topic progress bar

Default "no topics" red bar does not turn red when adding a new week, only once it is updated in another way (e.g. adding a subtopic to the week or moving a subtopic around within it)

### Styling

Height is hard coded to a pixel value in order to allow for individual scroll bars on each column. However, this causes a obvious scaling problem.

### Download button

the object used to download the curriculum as a csv is only updated when an existing version is loaded, not when in is created or a new type is created. This can likely be fixed by adding the appropriate function call to those areas or adding an event listener. also The button is only displayed similarly, when a version is loaded.

