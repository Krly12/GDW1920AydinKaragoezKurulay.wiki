|      | Primaryressourcen | Subressourcen | Listenressourcen | Pfadparameter | Queryparameter |
|------| ----------------- | ------------- |----------------- | ------------- | -------------- | 
| Mitglieder | member/{member_id} | courses, courses/{course_id},cars, cars/{cars_id} | /member/ | {member_id} | ?vorname=Tom&nachname=Jakubassa |
| Mitarbeiter | trainer/{trainer_id} | courses, courses/{course_id} | /employees/ | {employee_id} | ?vorname=Tina&nachname=Mai |
