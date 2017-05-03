# Code coverage dokumentáció
-- Kovács Tibor

### Előkészítés, bekonfigurálás
A UnitTest branch létrehozása után letöltöttem a projektet az Android Studio beépített verziókezelőjének segítségével, és lefuttattam az eszközbe épített tesztelő és kód lefedettséget mérő eszközt. Mivel az eredeti forráskód csak egy példa tesztet tartalmazott, ami az alkalmazás szempontjából irreleváns volt, így a **kezdeti kód lefedettség 0% volt** (egy kódsor sem volt érintett a tesztelésben).

Majd amint elkészült az első, a projekthez kapcsolódó unit teszt, lefuttattam az ellenőrző eszközöket, hogy megbizonyosodjak róla, tényleg - jól - működnek. Amint ez megvolt, megvártam, hogy a UnitTesting feladatrésszel kapcsolatban elkészüljenek a unit tesztek. Amikor megpróbáltam lehúzni a módosításokat, a gradle build file-ja miatt merge conflict-om volt, amit utána sikerült feloldani. Ahogy sikerült lehúzni a teszteket lefuttattam a kód lefedettség mérő eszközt, majd ennek az eredményei alapján nekiálltam a tesztkészlet bővítésének, hogy a kód lefedettség növekedjen. **A teljes forráskód lefedettsége 1% volt ekkor.**