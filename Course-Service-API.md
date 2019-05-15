# Course
**REQUEST**

/api/courses/<br>
/api/courses/_{courseId}_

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
    "private_files": [
       {
            "id": "1a5b3035-cb31-493a-969f-6123e9d03344",
            "filePath": "C:\\Users\\haeri\\Documents\\GitHub\\MasterProjekt\\Course-Service\\course_repositories\\mp-access\\course_structure\\assignment_01\\exercise_01\\private\\testSuite.py",
            "fileName": "testSuite",
            "fileExtension": "py",
            "fileContent": "This is definitely a pythoon file",
            "mediaType": false
        }
    ],
   "public_files": [],
   "resource_files": [],
   "solution_files": []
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
    "filePath": "mp-access\\course_structure\\image.png",
    "fileName": "testSuite",
    "fileExtension": "py",
    "fileContent": "",
    "mediaType": true
}
```