
Meil pole kasutajate süsteemi, ehk pole hirmu, et kasutajad näevad teiste kasutajate informatsiooni.

Meie koodis on hetkel ainult 2 Rest endpointi, mille poole URLiga pöörduda.  
* localhost:8080/getShowsOnDate?date=yyyy-MM-dd
* localhost:8080/getCinemasOnDate?date=yyyy-MM-dd

* Filmi nime ja kinode järgi sorteerimine ja filtreerimine on realiseeritud Front-endis.
Eelpool kirjeldatud kuupäeva formaat on ainuke, mida aktsepteeritakse. Vastasel juhul antakse tuleb statuse kood 400 (bad Request), type mismatch errori tõttu (pilt allpool).

* SQL injection. Sarnaselt valele kuupäeva formaadile pole võimalik sinna date asemele või lõppu lisada sql lauseid. Antakse kohe type mismatch error, sest JPA loeb sisestatud teksti ühe parameetrina ning stringist pole võimalik kuupäeva luua, mida on näha ka errori kirjeldusest (Pildid allpool)



Korrektsed pärgingud:


![Correct Shows](https://user-images.githubusercontent.com/31853370/39250997-e989c3b4-48aa-11e8-8681-056227559dce.JPG) 
![Correct cinemas](https://user-images.githubusercontent.com/31853370/39251001-ea44d2da-48aa-11e8-9453-c22aeb247ee2.JPG)


Mittekorrektsed päringud: 
* Vale kuupäeva formaat
![wrongDateFormat](https://user-images.githubusercontent.com/31853370/39251798-ceb773ea-48ac-11e8-9260-34027610e452.JPG)

* SQL injection
![SQLInjection](https://user-images.githubusercontent.com/31853370/39252229-ddffd166-48ad-11e8-885f-b05757b64a04.JPG)

* SQL injection 2
![err3](https://user-images.githubusercontent.com/31853370/39252383-32ad54ea-48ae-11e8-9e5f-a197550a85ab.JPG)