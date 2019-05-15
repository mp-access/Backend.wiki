**REQUEST**

/api/courses/<br>
/api/courses/{courseId}

**RESPONSE**

```json
{
    "id": "31ee2054-cbbe-41bc-b5bf-98140cb46cb9",
    "title": "Informatics 2",
    "description": "Algodat + Modelling",
    "owner": "dr.prof@uzh.ch",
    "startDate": "2019-09-22T00:00:00.000+0000",
    "endDate": "2020-01-01T00:00:00.000+0000",
    "assignmentids": [
        "1b7d0fe5-ca08-4c3a-b6f6-c13daddc137b",
        "4dc19445-f753-49af-b3ab-084e00fb10ad"
    ]
}
```
<hr>

**REQUEST**

/api/courses/{courseId}/assignments/<br>
/api/courses/{courseId}/assignments/{assignmentId}

**RESPONSE**

```json
{
    "id": "31ee2054-cbbe-41bc-b5bf-98140cb46cb9",
    "title": "Informatics 2",
    "description": "Algodat + Modelling",
    "publishDate": "2019-09-22T00:00:00.000+0000",
    "dueDate": "2020-01-01T00:00:00.000+0000",
    "exerciseids": [
        "1b7d0fe5-ca08-4c3a-b6f6-c13daddc137b",
        "4dc19445-f753-49af-b3ab-084e00fb10ad"
    ]
}
```
<hr>

**REQUEST**

/api/courses/{courseId}/assignments/{assignmentId}/exercises/{id}

**RESPONSE**

```json
{
    "id": "31ee2054-cbbe-41bc-b5bf-98140cb46cb9",
    "type": "code",
    "language": "python",
    "question": "What is 1+1",
    "private_files": {
        "content": "Some content",
        ""
    },
   "public_files": [
        ...
    ],
   "resource_files": [
       ...
    ],
    "solution_files": [
       ...
    ]
}
```

