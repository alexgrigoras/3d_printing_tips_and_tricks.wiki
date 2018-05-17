# Imprimarea 3D. Sfaturi si Trucuri

## Pentru ce este acest repository? ##

### Cuprins: ###

###  Atenție: ###

**Conectarea la serverul de servicii: http://localhost:5003/TestManagerWebServices/`**

### Versiune: ###
1.0 alfa

### Cerinţe: ###

 * Java SE Development Kit 8
 * Apache Tomcat 8.5
 * Eclipse IDE for Java EE Developers Oxygen 2
 * Maven

### Detalii: ###
HTTP methods: `GET`, `POST`, `PUT`, `DELETE` and `PATCH` utilizate de serviciile web REST:

HTTP method | `/api/test`           
----------- | ---------------------------------- 
`GET`       | *Returnează testele*              
`POST`      | *Adaugă un test*                
`PUT`       | N/A (înlocuieşte testele) 
`DELETE`    | N/A (Şterge un test) 
`PATCH`     | N/A (Nu e utilizat in general!)          

Repository-ul conţine proiectul Maven TestManager ce are următoarele module:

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

### Website: ###
[Imprimarea 3D. Sfaturi si Trucuri](http://3dprinting.alexgrigoras.xyz/)

### Membrii: ###
* Grigoras Alexandru [lider]
* Bodnariu Andreea
* Luncanu Iuliana
* Suflet Ioan
