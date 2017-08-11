# BAMPhoenix REST api documentation  
  
All REST endpoints will be prefixed with **/rest/api/v1/**_{endpoint}_  
Current version of the api only supports **_GET_** and **_POST_** methods only  
***
* <a href="#users">Users</a>
  * <a href="#users-all">Get All Users</a>  
  * <a href="#users-all-trainers">Get All Trainers</a> 
  * <a href="#users-all-associates">Get All Associates</a> 
* <a href="#batches">Batches</a>  
* <a href="#calendar">Calendar</a>  
***
<h1 id="#users">Users</h1>  
<h2 id="users-all">Get All Users</h2>  
  
 **GET** **/rest/api/v1/Users/**  
* Returns a JSON array of all users along with information about each user.
* **_SECURITY RISK_**: The list returned currently includes passwords.  
  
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
* **_SECURITY RISK_**: The list returned currently includes passwords. 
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
* **_SECURITY RISK_**: The list returned currently includes passwords. 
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
*** 
<h1 id="#batches">Batches</h1>  
  
  **/rest/api/v1/Batches/**_{endpoint}_  
*** 
<h1 id="#calendar">Calendar</h1>  
  
  **/rest/api/v1/Calendar/**_{endpoint}_  
***

