## Előkészületek

Először upgrade-eltem a Gradle plugin verzióját 2.3.1-re és magát a Gradle-t 3.3-ra, mert figyelmeztetéseket dobott az Android Studio.

Létrehoztam az új package-et a tesztekhez (utils), a main package struktúrájához igazodva.
Létrehoztam a HabitoDateUtilsUnitTest osztályt, és megírtam az első tesztmetódust, ehhez a JUnit framework metódusait használtam.

build.gradle-ben hozzáadtam a függőséget:

`testCompile 'junit:junit:4.12'`

A tesztosztályban importáltam a szükséges csomagot:

`import static org.junit.Assert.*;`

## HabitoDateUtils tesztek

Írtam további 4 unit tesztet a HabitoDateUtils osztály tesztelésére, itt is a JUnit assertTrue(), asserFalse() metódusait felhasználva. A tesztek egyből sikeresek voltak.

# Mockito hozzáadása

A build.gradle fájlban hozzáadtam az új Mockito függőséget:

`compile group: 'org.mockito', name: 'mockito-all', version: '1.10.19'`

## Habit tesztek

A modell osztályok többsége final módosítóval volt ellátva, ami nem mockolható, csak Mockito 2-béta használatával, ezért közös megyegyezés után eltávolítottam a HabitRecord osztályról a final módosítót, ezzel tesztelhetővé téve a Habit osztályt.

Létrehoztam a HabitUnitTest osztályt, amiben felhasználtam a Mockito csomagokat, például a HabitRecord mockolására.

`import org.mockito.Mockito;`
`import static org.mockito.Mockito.times;`
`import static org.mockito.Mockito.verify;`
`import static org.mockito.Mockito.when;`

Írtam egy inicializáló metódust és öt tesztmetódust, amik sikeresek voltak.

## Összefoglalás

Összességében nem volt egyszerű ehhez a projekthez unit teszteket írni, mert a komponensek nehezen tesztelhetőek egymástól függetlenül. A legtöbb osztályban található Android-specifikus tulajdonság, ami miatt inkább integrációs teszteket lenne egyszerű készíteni. A models és utils package mentes ezektől, viszont a legtöbb models-beli osztály final volt, tehát nem mockolható. Sok osztály metódusaiban találtam belső példányosítást, ami szintén megnehezíti a unit tesztek írását, hiszen ezektől függ a tesztelendő osztály, és nem tudjuk ezeket mockolni.

