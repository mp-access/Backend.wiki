# All Requests

/api/courses/<br>
/api/courses/`{courseId}`<br>
/api/courses/`{courseId}`/assignments/`{assignmentId}`<br>
/api/exercises/`{exerciseId}`<br>
/api/exercises/`{exerciseId}`/files/`{fileId}`<br>

<hr>

# Course
**REQUEST**

/api/courses/<br>
/api/courses/`{courseId}`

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

# Assignment
**REQUEST**

/api/courses/_{courseId}_/assignments/<br>
/api/courses/_{courseId}_/assignments/_{assignmentId}_

VORSCHLAG: Wie wäre es wenn wir nur `/api/assignments/_{assignmentId}_` machen würden?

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

# Exercise
**REQUEST**

/api/courses/_{courseId}_/assignments/_{assignmentId}_/exercises/_{exerciseId}_

**RESPONSE**

```json
{
    "id": "31ee2054-cbbe-41bc-b5bf-98140cb46cb9",
    "type": "code",
    "language": "python",
    "question": "What is 1+1",
    "public_files": [
       {
            "id": "1a5b3035-cb31-493a-969f-6123e9d03344",
            "path": "\\testSuite.py",
            "name": "testSuite",
            "extension": "py",
            "content": "This is definitely a pythoon file",
            "mediaType": false
        }
    ],
   "resource_files": []
}
```
<hr>

# File
**REQUEST**

/api/courses/_{courseId}_/assignments/_{assignmentId}_/exercises/_{exerciseId}_/files/_{fileId}_

**RESPONSE**
```json
{
    "id": "1a5b3035-cb31-493a-969f-6123e9d03344",
    "path": "\\image.png",
    "name": "testSuite",
    "extension": "py",
    "content": "",
    "mediaType": true
}
```