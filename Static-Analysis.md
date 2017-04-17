# Static Analysis dokumentáció
\- Ujhelyi Benedek

Először is hozzákapcsoltam a Codacy-t a github-hoz:  
[Codacy dashboard](https://www.codacy.com/app/IET_HF/Habito/dashboard)

Ezután megnéztem, milyen kódolási hibákra hívja fel a figyelmet, és ezeket javítottam ki a projektben.

### Fel nem használt változók, paraméterek
A problémák nagy részét elég egyszerű volt megoldani, ugyanis sok helyen hívta fel a figyelmet a Codacy arra, hogy nem használt változók vannak, így például több osztály tartalmazott egy TAG mezőt, amit eltávolítottam:

pl. ReminderUtils:
```
public class ReminderUtils {

        private static final String TAG = "ReminderUtils";    //törölve
        //(...)
```
Ehhez hasonlóan távolítottam el a nem használt import -okat, illetve egy nem használt osztályt is eltávolítottam: ColorUtils

### Explicit láthatósági beállítások
Több helyen előfordult az, hogy változóknak, függvényeknek nem volt megadva explicit, hogy milyen láthatóságúak. Hogy ne default legyen, ezeket általában ```protected``` kulcsszóval láttam el.

pl. 
```
public class EditHabitActivity extends AppCompatActivity 
    implements TimePickerFragment.OnTimeSetListener {

    //(...)

    @BindView(R.id.et_habit_name)
    EditText nameEditText;            //protected hozzáadva

    @BindView(R.id.spinner_reset)
    Spinner resetFrequencySpinner;    //protected hozzáadva

    @BindView(R.id.et_habit_target)
    EditText targetEditText;          //protected hozzáadva

    @BindView(R.id.tv_reminder_time)
    TextView reminderTimeTextView;    //protected hozzáadva

    (...)
```

### Egyéb, ritkább javítások:
Ezek közé tartozik például az, hogy egy ```switch case``` -hez hozzáadtam egy default ágat (pl. HabitList.sort() -ban), illetve, hogy ahol nem volt konzisztens a kódolási stílus (sehol nem fordult elő aláhúzást, csak ott), azt is kijavítottam.

pl.
```
public class ExampleUnitTest {
    @Test
    public void additionIsCorrect() throws Exception {    // ->  additionIsCorrect()
    //(...)
    }  
```

Ezekkel a javításokkal a Codacy "B" értékeléséről "A"-ra sikerült feljavítani a projektet.
A legjelentősebb javulás az "Error Prone" hibák javításában történt, ahol 40%-ról 89%-ra sikerült ugrani. (a 100%-ot nem tudtam elérni, mivel azt nem érzékeli, hogy dokumentáltam a szerinte dokumentálatlan függvényeket.)

Itt látható egy fotó a kezdeti Codacy érétkelésről:
![](https://github.com/balazsczap/Habito/blob/StaticAnalysis/WikiDocumentation/Codacy/CodacyInit.jpg)


Ez pedig a hibák kijavítása utáni kép:
![](https://github.com/balazsczap/Habito/blob/StaticAnalysis/WikiDocumentation/Codacy/CodacyFinish.JPG)

A főbb commit-ok a témához tartozó issue-ban vannak belinkelve.
