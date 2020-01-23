|      | Primaryressourcen | Subressourcen | Listenressourcen | Pfadparameter | Queryparameter |
|------| ----------------- | ------------- |----------------- | ------------- | -------------- | 
| Mitglieder | member/{member_id} | courses, courses/{course_id}, cars, cars/{cars_id} | /member/ | {member_id} |      ?Vorname=Tom&Nachname=Jakubas |
| Mitarbeiter | trainer/{trainer_id} | courses, courses/{course_id} | /employees/ | {employee_id} | ?Vorname=Tina&Nachname=Mai |
| Kurse | courses/{course_id} | trainer, trainer/{employee_id} | /courses/ | {course_id} | ?Kurse=Zumba&Uhrzeit=1Uhr |
| Fahrzeuge | cars/{car_id} |   | /cars/ | {car_id} | ?Marke=VW&Model=Golf |



