# Code coverage dokumentáció
-- Kovács Tibor

### Előkészítés, bekonfigurálás
A UnitTest branch létrehozása után letöltöttem a projektet az Android Studio beépített verziókezelőjének segítségével, és lefuttattam az eszközbe épített tesztelő és kód lefedettséget mérő eszközt. Mivel az eredeti forráskód csak egy példa tesztet tartalmazott, ami az alkalmazás szempontjából irreleváns volt, így a **kezdeti kód lefedettség 0% volt** (egy kódsor sem volt érintett a tesztelésben).

Majd amint elkészült az első, a projekthez kapcsolódó unit teszt, lefuttattam az ellenőrző eszközöket, hogy megbizonyosodjak róla, tényleg - jól - működnek. Amint ez megvolt, megvártam, hogy a UnitTesting feladatrésszel kapcsolatban elkészüljenek a unit tesztek. Amikor megpróbáltam lehúzni a módosításokat, a gradle build file-ja miatt merge conflict-om volt, amit utána sikerült feloldani. Ahogy sikerült lehúzni a teszteket lefuttattam a kód lefedettség mérő eszközt, majd ennek az eredményei alapján nekiálltam a tesztkészlet bővítésének, hogy a kód lefedettség növekedjen. **A teljes forráskód lefedettsége 1% volt ekkor.**

### Tesztek hozzáadása, kód lefedettség növelése
Először átnéztem a projektet, hogy melyik osztályokat, metódusokat lehet még tesztelni. Sajnos a projekt implementációja messze van az ideálistól, a legtöbb osztály legtöbb metódusa belehív az Android rendszerbe, UI és Firebase hívásokat végez, illetve az aktuális idővel/dátummal dolgozik, amit metóduson belül kér le, így nem nagyon lehet tesztelni. A UnitTesting részhez hasonlóan csak a models és a utils package-ben találtam olyan osztályt, amit tesztelni lehet. Így elkészítettem az általam tesztelhetőnek vélt metódusokhoz a teszteket, melyek nyomon követhetők az ide kapcsolódó issue-nál, ahol minden kommentben van link arra a commit-ra, ami után a mérés történt. 
Itt: [ISSUE](https://github.com/balazsczap/Habito/issues/4) 
 nyomon követhető a kód lefedettség növekedésének fejlődése.

### Kód lefedettség a projekt végén
A teljes forráskódot nézve az osztályok 19%-a érintett a tesztelésben, ami a **forrás soroknak a 8%-át** jelenti. Azonban ha figyelembe vesszük, hogy csak az említett két package-ben levő osztályokat tudtuk tesztelni, akkor ezek a számok sokkal jobbnak tűnnek:

A models package osztályainak **73%-a (11/15), metódusaiknak 42%-a (44/104) és a forrás sorainak 36%-a** (91/251) szerepel valamelyik tesztben. 
* A **HabitRecord** osztályt **lényegileg nem sikerült** tesztelni (2 metódus 2 sorát érintik a tesztek: 2% sor (2/93), 6% (2/33) metódus fedettség). 
* A **HabitList** osztály 20 metódusából 5-öt tudtunk tesztelni **(25%)**, ami az 50 forrás sorból 11-et **(22%)** jelent.
* A **Habit** osztály 18 metódusából 7-et tudtunk tesztelni **(38%)**, ami a 33 forrás sorból 11-et **(33%)** jelent.
* A **ReminderTime** osztály 12 metódusából 10-et tudtunk tesztelni **(83%)**, ami a 26 forrás sorból 20-at **(76%)** jelent.
* A **ResetFrequency** osztály 15 metódusából 14-et tudtunk tesztelni **(93%)**, ami a 37 forrás sorból 35-öt **(94%)** jelent.
* A **ReminderParameterObject és a ResetParameterObject** osztályoknál **100%-os fedést** értünk el.

A utils package osztályinak **28%-a (2/7), metódusainak 13%-a (6/46) és a forrás sorainak 11%-a** (20/179) szerepel valamelyik tesztben. 
* A **HabitoListUtils, HabitoScoreUtils, ReminderUtils, SharedPreferencesUtils** osztályokat a fent említett okok miatt **nem tudtuk** tesztelni, így 0%-os a fedettségük.
* A **HabitoDateUtils** osztály 21 metódusából 5-öt tudtunk tesztelni **(23%)**, ami a 70 forrás sorból 19-et **(27%)** jelent.
* A **HabitoStringUtils** osztály 2 metódusából 1-et tudtunk tesztelni **(50%)**, ami az 3 forrás sorból 1-et **(33%)** jelent, azonban **ez a teljes publikus API**-t lefedi.

[image: Project coverage](http://i.imgur.com/T2drQKs.jpg)

[image: Package coverage](http://i.imgur.com/ro9YsJ2.jpg)

[image: models package coverage](http://i.imgur.com/XtRshfW.jpg)

[image: utils package coverage](http://i.imgur.com/mNrJjRP.jpg)
