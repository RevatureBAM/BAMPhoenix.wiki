# BAMPhoenix REST api documentation  
  
All REST endpoints will be prefixed with **BAM/rest/api/v1/**_{endpoint}_  
Current version of the api only supports **_GET_** and **_POST_** methods only  
***
* <a href="#users">Users</a>  
* <a href="#batches">Batches</a>  
* <a href="#calendar">Calendar</a>  
***
<h1 id="#users">Users</h1>  
  
  **BAM/rest/api/v1/Users/**_{endpoint}_  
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
 
<h1 id="#batches">Batches</h1>  
  
  **BAM/rest/api/v1/Batches/**_{endpoint}_  
*** 
<h1 id="#calendar">Calendar</h1>  
  
  **BAM/rest/api/v1/Calendar/**_{endpoint}_  
***

