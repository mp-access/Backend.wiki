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
    "assignments": [
        {
            "id": "c33cd07e-fe7d-4a5b-bc54-981bcb2a7055",
            "title": "assignment1",
            "description": "string manipulation lab",
            "publishDate": "2001-12-15T00:00:00.000+0000",
            "dueDate": "2001-05-11T00:00:00.000+0000",
            "exercises": [
                {
                    "id": "a4097b1f-b476-4c63-9911-8efacc61f4ea",
                    "type": "code",
                    "language": "python"
                }
            ]
        }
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
    "id": "c33cd07e-fe7d-4a5b-bc54-981bcb2a7055",
    "title": "assignment1",
    "description": "string manipulation lab",
    "publishDate": "2001-12-15T00:00:00.000+0000",
    "dueDate": "2001-05-11T00:00:00.000+0000",
    "exercises": [
        {
            "id": "a4097b1f-b476-4c63-9911-8efacc61f4ea",
            "type": "code",
            "language": "python"
        }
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

