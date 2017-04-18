# CI beüzemelése (dokumentáció)

#### Létrehoztam a .travis.yml fájlt, a Travis oldalán található [Androidos útmutató](https://docs.travis-ci.com/user/languages/android/) alapján.
  Először a `> java.lang.UnsupportedClassVersionError: com/android/build/gradle/AppPlugin : Unsupported major.minor version 52.0` üzenetet javítottam: szükség volt a 8-as JDK-ra
```yaml
jdk:
  - oraclejdk8
```

Ezt követően a következő hibaüzenetet kaptam:
```java
> You have not accepted the license agreements of the following SDK components:
  [Android SDK Build-Tools 25.0.2, Android SDK Platform 25].
```

Erre több próbálkozás után az jelentette a megoldást, hogy fel kellett venni a következő repositorykat a komponensek közé:
```yaml
  - extra-android-m2repository
  - extra-google-android-support
  - extra-google-m2repository
  - extra-android-support
```
(közben kikapcsoltam az email-értesítéseket, hiszen nem kritikus hiba jelenleg, ha nem buildelődik a projekt, így csak idegesítő volt)

Ez után már ment a build folyamat, viszont a lintelésen elbukott a buildelés: ez természetesen azért történt, mert a statikus kódanalízis előtt hoztam létre a build-rendszert. Ennek a megoldása az `app/build.gradle` fájl android{} részében kellett kikapcsolni a lint miatt való abortot:

```
lintOptions { 
  abortOnError false 
}
```
Ezt később vissza lehet majd kapcsolni, ha készen vagyunk a statikus analízissel.

Ez után a következő volt a hiba:
```java
Execution failed for task ':app:connectedDebugAndroidTest'.
> com.android.builder.testing.api.DeviceException: No connected devices!
```
Ez, mint kis utánajárás után kiderült, azért van, mert a projektünk emulátoron tesztel buildelés előtt.
Viszont, a 25-ös API-hoz nincs a Travis-en támogatás (4 build után derült ki), így a 22-es API-jű emulátorral kell tesztelni.
 
Az ezt megvalósító kódrészek:
```yaml
components:
  ...
  - android-22
  - sys-img-armeabi-v7a-android-22
...
before_script:
 - echo "Running before script"
 - echo no | android create avd --force -n test -t android-22 --abi armeabi-v7a
 - android list target
 - echo "Running emulator"
 - emulator -avd test -no-audio -no-window &
 - android-wait-for-emulator
 - adb shell input keyevent 82 &
```

#### Ez után volt először sikeres a build.

**Viszont 15-20 percig is eltarthat** (ennek ~80%-át az adja, hogy a Travis-en csak API22-ig van előre telepítve, a 23-24-25-es API-kat és a hozzájuk tartozó build toolokat a buildelés részeként kell feltelepíteni). 
Javítani próbáltuk azzal, hogy 22-es API-ra cseréljük a projektet, viszont ez pár függőséget tönkretett, így az egyszerűség kedvéért maradtunk a hosszú build folyamatnál.

Az issue felületén be vannak linkelve a főbb checkpointokhoz tartozó commitok.