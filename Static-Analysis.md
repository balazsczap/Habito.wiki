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


