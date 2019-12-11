in Issues hinterlegt 

Version 1

https://github.com/Krly12/GDW1920AydinKaragoezKurulay/issues/9#issue-536478518


Version 1 wurde verbessert, weil uns ein paar Denkfehler aufgefallen sind wie z.B. das es subscribes ohne ein publish existieren und andersrum. Auch wurden den Entitäten Oberbegriffe vergeben.


Version2 

https://github.com/Krly12/GDW1920AydinKaragoezKurulay/issues/9#issuecomment-564656166



## gym:

pub: cars/{car_id} = publiziert ein freies Fahrzeug

sub: members/{member_id} = möchte wissen, wer sich im Kurs anmeldet


## courses:

pub: courses = publiziert alle angebotenen Kurse, da ein anderes System sich dafür interessieren könnte

pub: courses/{course_id} = publiziert einen bestimmten Kurs der noch freie Plätze hat

sub: members/{member_id} = möchte wissen, wer sich in dem Kurs anmeldet


## employees:

pub: employees/{employee_id} = publiziert den Trainer, der ein Kurs leitet 

sub: members/{member_id} = macht sub auf members/{member_id}, damit er weiß wer sich für ein Kurs anmeldet


## members:

pub: members/{member_id} = publiziert ein Mitglied der sich anmeldet

sub: course = interessiert sich für alle angebotenen Kurse

sub: course/{course_id} = interessiert sich für einen bestimmten Kurs (für einen der noch freie Plätze hat)

sub: cars/{car_id} = möchte wissen, welche Fahrzeuge noch reserviert werden können

sub: employees/{employee_id} = interessiert sich für einen bestimmten Kurstrainer



