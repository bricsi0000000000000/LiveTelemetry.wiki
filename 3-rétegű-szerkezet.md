A szoftvert a 3 rétegű modell szerint készítettem el. Alulról felfele: adatelérési réteg, logikai réteg, megjelenítési réteg. A programban ezeket DataAccess, BusinessLogic és UI néven neveztem el.

## Adatelérési réteg

Ez a réteg felelős az adatok feldolgozásáért, legyen az adatok beszerzése vagy elküldése. Ebben a rétegben olvasom be fájlból a konfigurációs fájlt, illetve azokat a fájlokat amik szükségesek a program működéséhez, mint például a csoprotok (groups) és az oldal sablonok (page templates).

Ezek mellett ebben a rétegben történnek meg az api hívások, amik a versenyautóból származó szenzorok illetve a hozzá tartozó adatok elérését jelentik.
Ebben a rétegben nem szűröm meg az adatokat, itt csak az adatok bizonságos elérése van biztosítva.

## Logikai réteg

Ez a réteg köti össze az adatelérési és a megjelenítési réteget. Ebben a rétegben történnek az adatok feldolgozása. Az én esetemben legtöbbször ez a réteg csak továbbhív az adatelérési rétegbe.

## Megjelenítési réteg

Ez a réteg felelős a felhasználói felület megjelenítéséért. Az adatok eléréséhez egyszerűen csak behív a logikai rétegbe, az pedig visszaadja azokat az adatokat amik már készek a megjelenítésére.
