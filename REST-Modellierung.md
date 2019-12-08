Mitglieder

Ressource         | Methode | Semantik                                                  | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|-----------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
member            | GET     | Ruft alle Mitglieder ab                                   |                             | Application/json   | 200 OK, 404 Not Found, 500 internal error|
member/{member_id}| GET     | ruft Informationen eines bestimmten Mitglieds ab          |                             | application/json   | 200 OK, 404, 500, 400                    |
member/id         | PUT     | aktualisiert Informationen über ein   bestimmten Mitglied | application/json            | application/json   | 200,204,404,409,500                      |
member            | POST    | fügt ein neues Mitglied hinzu                             | application/json            | application/json   | 201, 400, 500                            |
member/{member_id}| DELETE  | entfernt ein bestimmtes Mitglied                          | application/json            | application/json   | 204, 404, 405, 503                       |




Mitarbeiter (Trainer)

Ressource         | Methode | Semantik                                                     | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|--------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/employees        | GET     | Abrufen nach Informationen von allen Mitarbeitern (Trainern) |                             | application/json   | 200,404,400,500                          |
/employees/{id}   | GET     | Abfrage nach Informationen eines bestimmten Mitarbeiters     |                             | application/json   | 200,404,400,500                          |
/employees/{id}   | PUT     | Aktualisieren der Informationen eines bestimmten Mitarbeiters| application/json            | application/json   | 200,204,404,409,500                      |
/employee         | POST    | Hinzufügen eines neuen Mitarbeiters                          | application/json            | application/json   | 201,400,500                              |
/employee/{id}    | DELETE  | Entfernen eines bestimmten Mitarbeiters                      | application/json            | application/json   | 204,404,405,503                          |
                       


                                                       
Kurse

Ressource         | Methode | Semantik                                                     | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|--------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/courses          | GET     | Ausgabe aller Kurse                                          |                             | application/json   | 200,404,400,500                          |
/courses/{id}     | GET     | Ausgabe der Informationen von einem bestimmten Kurs          |                             | application/json   | 200,400,404,500                          |
/courses/{id}     | PUT     | Aktualisiert Informationen von einem bestimmten Kurs         | application/json            | application/json   | 200,204,404,409,500                      |
/courses          | POST    | Hinzufügen eines neuen Kurses                                | application/json            | application/json   | 201,400,500                              |
/courses/{id}     | DELETE  | Löschen eines Kurses                                         | application/json            | application/json   | 204,404,405,503                          |





Fahrzeug

Ressource         | Methode | Semantik                                                         | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|------------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/coars            | GET     | Ausgabe aller Fahrzeuge                                          |                             | application/json   | 200,404,400,500                          |
/cars/{id}        | GET     | Ausgabe der Informationen von einem bestimmten Fahrzeug          |                             | application/json   | 200,400,404,500                          |
/cars/{id}        | PUT     | Aktualisiert Informationen von einem bestimmten Fahrzeug         | application/json            | application/json   | 200,204,404,409,500                      |
/cars             | POST    | Hinzufügen eines neuen Fahrzeugs                                 | application/json            | application/json   | 201,400,500                              |
/cars/{id}        | DELETE  | Löschen eines Fahrzeugs                                          | application/json            | application/json   | 204,404,405,503                          |                          
