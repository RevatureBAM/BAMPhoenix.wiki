# BAMPhoenix REST api documentation  
  
All REST endpoints will be prefixed with **/rest/api/v1/**_{endpoint}_  
Current version of the api only supports **_GET_** and **_POST_** methods.
***
* <a href="#users">Users</a>
  * <a href="#users-all">Get All Users</a>  
  * <a href="#users-all-trainers">Get All Trainers</a> 
  * <a href="#users-all-associates">Get All Associates</a> 
  * <a href="#users-by-batch">Get Associates By Batch ID</a>  
  * <a href="#users-drop">Drop Associate From Batch **DEPRECATED**</a>  
  * <a href="#users-remove">Remove Associate From Batch</a>  
  * <a href="#users-update">Update User</a>  
  * <a href="#users-register">Register New User</a>  
  * <a href="#users-add">Add User to Batch</a>  
* <a href="#batches">Batches</a>  
  * <a href="#batches-all">All Batches</a>  
  * <a href="#batches-past">Past Batches</a>  
  * <a href="#batches-future">Future Batches</a>  
  * <a href="#batches-in-progress">Single Batch In Progress (for a trainer)</a>  
  * <a href="#batches-all-in-progress">All Batches In Progress</a>  
  * <a href="#batches-by-id">Batch by Id</a>  
  * <a href="#batches-edit">Edit Batch</a>  
  * <a href="#batches-batch-types">All Batch Types</a>  
* <a href="#calendar">Calendar</a>
* <a href="#curriculum">Curriculum</a>  
  * <a href="#curriculum-all">Get All Curriculum</a>  
  * <a href="#curriculum-get">Get Curriculum By Id</a>  
  * <a href="#curriculum-schedule">Get Curriculum Schedule By Id</a>  
  * <a href="#curriculum-subtopics">Get All Subtopics</a>  
***
<h1 id="#users">Users</h1>  
<h2 id="users-all">Get All Users</h2>  
  
 **GET** **/rest/api/v1/Users/All**  
* Returns a JSON array of all users along with information about each user.
  
````
[
    {
        "userId": 2300,
        "fName": "Giles",
        "mName": "Nelson",
        "lName": "Piles",
        "email": "piles@mail.com",
        "pwd": "*****",
        "role": 1,
        "batch": {...},
        "phone": "1234567890",
        "phone2": null,
        "skype": "piles@skype"
    },
    {
        "userId": 2450,
        "fName": "Roktim",
        "mName": null,
        "lName": "Barkakati",
        "email": "barkakatirb@gmail.com",
        "pwd": "*****",
        "role": 1,
        "batch": {...}
        },
        "phone": "8134530593",
        "phone2": "8134530593",
        "skype": null
    },
    {...}
]
````  
<h2 id="users-all-trainers">Get All Trainers</h2>  

**GET**  **/rest/api/v1/Users/AllTrainers**
* Returns a JSON array of all users with a "role": 2 (trainers), along with their information.
````
[
    {
        "userId": 3,
        "fName": "Bobby",
        "mName": "Higsby",
        "lName": "Jacklepappy",
        "email": "rl@revature.com",
        "pwd": "****",
        "role": 2,
        "batch": null,
        "phone": "8134530593",
        "phone2": null,
        "skype": "bob@skype.co",
        "pwd2": null
    },
    {
        "userId": 2,
        "fName": "John",
        "mName": "L",
        "lName": "Collin",
        "email": "jc@revature.com",
        "pwd": "****",
        "role": 2,
        "batch": null,
        "phone": "222",
        "phone2": null,
        "skype": null,
        "pwd2": null
    },
    {...}
]
````
<h2 id="users-all-associates">Get All Associates</h2>  

**GET**  **/rest/api/v1/Users/AllAssociates** 
* Returns a JSON array of all users with a "role": 1 (associates), along with their information.
````
[
    {
        "userId": 2300,
        "fName": "Giles",
        "mName": "Nelson",
        "lName": "Piles",
        "email": "piles@mail.com",
        "pwd": "*****",
        "role": 1,
        "batch": {
            "id": 1,
            "name": "1708-java-batch",
            "startDate": 1500905721297,
            "endDate": 1506694534488,
            "trainer": {...},
            "type": {...}
        },
        "phone": "20855",
        "phone2": null,
        "skype": "piles@skype",
        "pwd2": null
    },
    {
        "userId": 2450,
        "fName": "Roktim",
        "mName": null,
        "lName": "Barkakati",
        "email": "barkakatirb@gmail.com",
        "pwd": "*****",
        "role": 1,
        "batch": {...},
        "phone": "8134530593",
        "phone2": "8134530593",
        "skype": null,
        "pwd2": null
    },
    {...}
]
````

<h2 id="users-by-batch">Get Associates By Batch ID</h2>  

**GET**  **/rest/api/v1/Users/InBatch?batchId={id}** 
* **Request Param:**  integer for batch id.  
* Returns a JSON array of all users with a "role": 1 (associates) that belong to a given batch, along with their information.
* _Sample call **GET** /rest/api/v1/Users/InBatch?batchId=5_
````
[
    {
        "userId": 1,
        "fName": "Carlos",
        "mName": "D",
        "lName": "Rubiano",
        "email": "cr@mail.com",
        "pwd": "*****",
        "role": 1,
        "batch": {
            "id": 5,
            "name": "1705-java-batch",
            "startDate": 1496134800000,
            "endDate": 1502470800000,
            "trainer": {...},
            "type": {...}
        },
        "phone": "1234",
        "phone2": null,
        "skype": "live:1293192",
        "pwd2": null
    },
    {
        "userId": 4,
        "fName": "Val",
        "mName": null,
        "lName": "Firpo",
        "email": "test1@test.gov",
        "pwd": "*****",
        "role": 1,
        "batch": {...},
        "phone": "111-111-1111",
        "phone2": null,
        "skype": "valfirps",
        "pwd2": null
    },
    {...}
]
````

<h2 id="users-drop">Drop a User from their batch **DEPRECATED**</h2>  

**POST**  **/rest/api/v1/Users/Drop** 
* Request Params: _userId_, the id for the user you want to remove from a batch.  
* This does not remove the user from the database, it only removes the batch that they are currently associated with.  
* This method also returns a JSON array of the batch from which the user was removed.
* **DEPRECATED** This method no longer works since it changes user_role from 1 to 0.  This needs to be removed.
* _Sample call **POST** /rest/api/v1/Users/Drop (request param **userId = 200**)_
````
[
    ...
]
````

<h2 id="users-remove">Remove a User From Their Current Batch</h2>  

**POST**  **/rest/api/v1/Users/Remove** 
* Request Params: _userId_, the id for the user you want to remove from a batch.  
* This does not remove the user from the database, it only removes the batch that they are currently associated with.  
* This method also returns a JSON array of the batch from which the user was removed.
* _Sample call **POST** /rest/api/v1/Users/Remove (request param **userId = 200**)_
````
[
    ...
]
````

<h2 id="users-update">Update a User's Basic Information</h2>  

**POST**  **/rest/api/v1/Users/Update** 
* Request Body: a user JSON object with changes to information (must not have different email)
* This method finds the user by his/her email and updates the information of that user. 
* Nothing is returned from this method.
* _Sample call **POST** /rest/api/v1/Users/Update (request body **Some User**)_  


<h2 id="users-register">Register a New User</h2>  

**POST**  **/rest/api/v1/Users/Register** 
* Request Body: a user JSON object with new email address
* This creates a new user in the database with a role of 1 (associate role)
* This method will throw an exception "Email exists in database" if the email already belongs to a user.
* Nothing is returned from this method.
* _Sample call **POST** /rest/api/v1/Users/Register (request body **A User with new/unique email**)_  



<h2 id="users-add">Add User to a Batch</h2>  

**POST**  **/rest/api/v1/Users/Add** 
* Request Parameters: a _USERID_ and a _BATCHID_
* This adds the user (with given userid) to the batch (with given batchid).
* This method returns all users not in a batch after performing the changes.
* _Sample call **POST** /rest/api/v1/Users/Add (request body **userid=1** and **batchid=2**)_  
````
[
    Currently incomplete
]
````
*** 
<h1 id="#batches">Batches</h1>  
  
  **/rest/api/v1/Batches/**_{endpoint}_  
  
<h2 id="batches-all">All Batches</h2>  

**GET**  **/rest/api/v1/Batches/All**  
* Returns JSON array of all batches 
* _Sample call **GET** /rest/api/v1/Batches/All_  

````
[
    {
        "id": 20252,
        "name": "1611 Nov28 SDET",
        "startDate": 1480309200000,
        "endDate": 1486702800000,
        "trainer": {
            "userId": 11,
            "fName": "Yuvi",
            "mName": null,
            "lName": "Damodaran",
            "email": "esyuvi@revature.com",
            "pwd": "********************",
            "role": 2,
            "batch": null,
            "phone": "8675309",
            "phone2": null,
            "skype": "suv_skype",
            "pwd2": null,
            "assignForceID": 7
        },
        "type": {
            "id": 3,
            "name": "SDET",
            "length": 10
        }
    },
    {
        "id": 20253,
        "name": "1611 Nov14 Java",
        "startDate": 1479099600000,
        "endDate": 1486098000000,
        "trainer": {...},
        "type": {...}
    },
    {...}
]
````
  
<h2 id="batches-past">Past Batches</h2>  
**GET**  **/rest/api/v1/Batches/Past**  
* Returns JSON array of batches with end dates that have passed.
* _Sample call **GET** /rest/api/v1/Batches/Past_  
  
````
[
  {same as previous example except only batches with end dates that are in the past}
]
````
  
<h2 id="batches-future">Future Batches</h2>  
**GET**  **/rest/api/v1/Batches/Future**  
* Returns JSON array of batches that have not started yet.
* _Sample call **GET** /rest/api/v1/Batches/Future_  
  
````
[
  {same as previous example except only batches with start dates that are in the future}
]
````
  
<h2 id="batches-in-progress">Single Batch In Progress (for a trainer)</h2>  
**GET**  **/rest/api/v1/Batches/InProgress**  
* Request Params: _email_
* Returns a single JSON batch object for a given trainer.
* _Sample call **GET** /rest/api/v1/Batches/InProgress?email=rl@revature.com_  
  
````
{
    "id": 5,
    "name": "1705-java-batch",
    "startDate": 1493769600000,
    "endDate": 1505433600000,
    "trainer": {
        "userId": 3,
        "fName": "Ryan",
        "mName": "R",
        "lName": "Lessley",
        "email": "rl@revature.com",
        "pwd": "*****************************",
        "role": 2,
        "batch": null,
        "phone": "1234567890",
        "phone2": "8675309",
        "skype": "rl@revature.com",
        "pwd2": null,
        "assignForceID": 9
    },
    "type": {
        "id": 1,
        "name": "Java",
        "length": 10
    }
````
  
<h2 id="batches-all-in-progress">All Batches In Progress</h2>  
**GET**  **/rest/api/v1/Batches/AllInProgress**  
* Returns JSON array of batches that are currently in progress for a given trainer.
* _Sample call **GET** /rest/api/v1/Batches/AllInProgress?email=rl@revature.com_  
  
````  
  
[
    "id": 5,
    "name": "1705-java-batch",
    "startDate": 1493769600000,
    "endDate": 1505433600000,
    "trainer": {
        "userId": 3,
        "fName": "Ryan",
        "mName": "R",
        "lName": "Lessley",
        "email": "rl@revature.com",
        "pwd": "*****************************",
        "role": 2,
        "batch": null,
        "phone": "1234567890",
        "phone2": "8675309",
        "skype": "rl@revature.com",
        "pwd2": null,
        "assignForceID": 9
    },
    "type": {
        "id": 1,
        "name": "Java",
        "length": 10
    },
    {...}
]
````
  
<h2 id="batches-by-id">Batch by ID</h2>  
  
<h2 id="batches-edit">Edit Batch</h2>  
  
<h2 id="batches-batch-types">Batch Types</h2>  
  
*** 
<h1 id="#calendar">Calendar</h1>  
  
  **/rest/api/v1/Calendar/**_{endpoint}_  
*** 
<h1 id="#curriculum">Curriculum</h1>  
  
  **/rest/api/v1/Curriculum/**_{endpoint}_  

<h2 id="curriculum-all">Get All Curriculum</h2>  
  
**GET**  **rest/api/v1/Curriculum/All**  
* Returns a JSON array of all the curriculums.
```
[
	{
		"curriculumName":"Java",
		"curriculumVersion":5,
		"curriculumCreator":{
			"userId":11250,
			"fName":"Fred",
			"mName":null,
			"lName":"Belotte",
			"email":"fred@revature.com",
			"pwd":"",
			"role":2,
			"batch":null,
			"phone":"8675309",
			"phone2":null,
			"skype":"fred_skype",
			"pwd2":null,
			"assignForceID":2
		},
		"curriculumModifier":null,
		"curriculumdateCreated":"08/30/2017",
		"curriculumNumberOfWeeks":5,
		"isMaster":0,
		"curriculumId":22
	}
]
```
*** 
<h2 id="curriculum-get">Get Curriculum By Id</h2>  
  
**GET**  **rest/api/v1/Curriculum/GetCurriculum?curriculumId=**_{id}_    
* Returns a JSON object of the selected curriculum.
***  
<h2 id="curriculum-schedule">Get Curriculum Schedule By Id</h2>  
  
**GET**  **rest/api/v1/Curriculum/Schedule?curriculumId=**_{id}_    
* Returns a JSON object of the schedule for a specific curriculum.  
* JSON object contains the subtopics for the schedule.
```
[	
	{
		"curriculumSubtopicId":22,
		"curriculumSubtopicNameId":{
			"id":29,
			"name":"Read from console(Scanner)",
			"topic":{
			"id":1,
			"name":"Java"
		},
		"type":{
			"id":1,
			"name":"Lesson"
		}
	},
		"curriculumSubtopicWeek":1,
		"curriculumSubtopicDay":2
	},
	{
		"curriculumSubtopicId":23,
		"curriculumSubtopicNameId":{
			"id":38,
			"name":"Thread- The thread model",
			"topic":{
				"id":1,
				"name":"Java"
			},
		"type":{
		"id":1,
		"name":"Lesson"
		}
	},
		"curriculumSubtopicWeek":1,
		"curriculumSubtopicDay":2
	},
	{...}
]
``` 
***  
<h2 id="curriculum-subtopics">Get All Subtopics</h2>  
  
**GET**  **rest/api/v1/Curriculum/TopicPool**    
* Returns a JSON array of all the subtopics.  
```
[
	{
		"id":188,
		"name":"C++",
		"topic":{
			"id":11,
			"name":".Net"
		},
		"type":{
			"id":1,
			"name":"Lesson"
		}
	},
	{...}
]
``` 