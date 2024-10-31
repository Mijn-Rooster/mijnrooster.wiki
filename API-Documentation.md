# Zermelo

<details>
<summary>[WIP] <code>GET</code> <code><b>/v1/school</b></code> <code>(Retrieve all schoolinformation from Zermelo, such as schoolId)</code></summary>

##### Parameters

 name      |  type     | data type               | description                                                           |
-----------|-----------|-------------------------|-----------------------------------------------------------------------|
 None      |  required | object (JSON or YAML)   | N/A  |


##### Returns
````
[
    {
        
    }
]
````

</details>

<details>
<summary>[WIP] <code>GET</code> <code><b>/v1/school/{schoolInSchoolYear}</b></code> <code>(Retrieve all schoolinformation from Zermelo, such as schoolId)</code></summary>

##### Parameters

 name      |  type     | data type               | description                                                           |
-----------|-----------|-------------------------|-----------------------------------------------------------------------|
 **schoolInSchoolYear**      |  required | int   | the Id of the school in a specific school year in Zermelo  |


##### Returns
````
[
    {
        
    }
]
````

</details>

<details>
<summary><code>GET</code> <code><b>/v1/school/{schoolInSchoolYear}/student/{studentId}</b></code> <code>(Retrieve all information about a student)</code></summary>

##### Parameters

 name      |  type     | data type               | description                                                           |
-----------|-----------|-------------------------|-----------------------------------------------------------------------|
 **schoolInSchoolYear**      |  required | int   | the Id of the school in a specific school year in Zermelo  |
 **studentId**      |  required | int   | the Id of student  |


##### Returns
````
[
    {
        "student": "138563",
        "departmentOfBranch": 1002208,
        "mentorGroup": 1005564,
        "mainGroup": 1005564,
        "firstName": "Mathis",
        "lastName": "Leenders",
        "mainGroupName": "hv2c",
        "prefix": null
    }
]
````

</details>

<details>
<summary>[WIP] <code>GET</code> <code><b>/v1/school/{schoolInSchoolYear}/teacher/{teacherId}</b></code> <code>(Retrieve all information about a teacher)</code></summary>

##### Parameters

 name      |  type     | data type               | description                                                           |
-----------|-----------|-------------------------|-----------------------------------------------------------------------|
 **studentId**      |  required | int   | the Id of the student  |
 endDate     |  required | int   | the Id of the student  |


##### Returns
````
[
    {
        "student": "138563",
        "departmentOfBranch": 1002208,
        "mentorGroup": 1005564,
        "mainGroup": 1005564,
        "firstName": "Mathis",
        "lastName": "Leenders",
        "mainGroupName": "hv2c",
        "prefix": null
    }
]
````

</details>

<details>
<summary><code>GET</code> <code><b>/v1/schedule/{studentId}</b></code> <code>(Get schedule appointments from Zermelo)</code></summary>

##### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| **studentId**      |  required | int   | the Id of student  |
| start    |  optional | int   |  Start date in UNIX timestamp   |
| end    |  optional | int   |  End date in UNIX timestamp   |



##### Returns
````
[
   {
        "id": 3435856,
        "appointmentInstance": 3277993,
        "start": 1730882400,
        "end": 1730885400,
        "locations": [
            "a030"
        ],
        "startTimeSlotName": "u03",
        "endTimeSlotName": "u03",
        "subjects": [
            "wi"
        ],
        "teachers": [
            "wro"
        ]
    },
    {
        "id": 3435563,
        "appointmentInstance": 3277578,
        "start": 1730804700,
        "end": 1730807100,
        "locations": [
            "a212"
        ],
        "startTimeSlotName": "u06",
        "endTimeSlotName": "u06",
        "subjects": [
            "gd"
        ],
        "teachers": [
            "too"
        ]
    },
    ...
]
````

</details>