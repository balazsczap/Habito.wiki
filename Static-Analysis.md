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
        (...)
```
Ehhez hasonlóan távolítottam el a nem használt import -okat, illetve egy nem használt osztályt is eltávolítottam: ColorUtils



