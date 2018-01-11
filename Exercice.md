### @POST
/api/exercice/
```json
{
    "title": "Exercice 2",
    "description": "qsmoigdhsmo zoeig oidshj oihgzgf",
    "inputFile": "pzigfosqihGOS EOIS GJOS SEFSSQFSQfsdf",
    "outputFile": "apoqijfqo soifjzemha epozijgfz,elds",
    "points": 10,
    "tournament": false,
    "creatingDate": 1511866473000,
    "tags": [1],
    "groups": [1],
    "results": []
}
```
### @GET

api/exercice/id  
api/exercice/id/inputFile  
api/exercice/id/outputFile  
api/exercice?search=a  
api/exercice?start=1  
api/exercice?limit=2  
api/exercice?group=1  
api/exercice?search=a&start=1&limit=2&group=1

### @DELETE
api/exercice/id

### @PUT
api/exercice
```json
{
    "title": "Exercice 2",
    "description": "qsmoigdhsmo zoeig oidshj oihgzgf",
    "inputFile": "pzigfosqihGOS EOIS GJOS SEFSSQFSQfsdf",
    "outputFile": "apoqijfqo soifjzemha epozijgfz,elds",
    "points": 10,
    "tournament": false,
    "creatingDate": 1511866473000,
    "tags": [1],
    "groups": [1],
    "results": []
}
```