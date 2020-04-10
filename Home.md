# 3D Printing. Tips and tricks

## What is this repository for? ##

### Content: ###

###  Connection: ###

**Connecting to the service server: http://localhost:5003/TestManagerWebServices/`**

### Version: ###
1.0 alpha

### Requirements: ###

 * Java SE Development Kit 8
 * Apache Tomcat 8.5
 * Eclipse IDE for Java EE Developers Oxygen 2
 * Maven

### Details: ###
HTTP methods: `GET`, `POST`, `PUT`, `DELETE` and `PATCH` used by REST web services:

HTTP method | `/api/test`           
----------- | ---------------------------------- 
`GET`       | *Returns the tests*              
`POST`      | *Adds a test*                
`PUT`       | N/A (Replace the tests) 
`DELETE`    | N/A (Delete test) 

The repository of the Maven TestManager project has the following modules:

* `TestManagerCore`
    + `ro.tutoriale3d.testmanager.core.Test`
    + `ro.tutoriale3d.testmanager.core.TestInterface`
    + `ro.tutoriale3d.testmanager.core.Utilizator`
* `TestManagerWebServices`
    + `ro.tutoriale3d.testmanager.db.DBManager`
    + `ro.tutoriale3d.testmanager.webservices.MyApplication`
    + `ro.tutoriale3d.testmanager.webservices.WebServiceApplications`
* `TestManagerClient`
    + `ro.tutoriale3d.testmanager.client.TestManagerClient`

### Contributors: ###
* Grigoras Alexandru [admin]
* Bodnariu Andreea
* Luncanu Iuliana
* Suflet Ioan
