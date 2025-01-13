Popis aplikace:
Aplikace umožňuje uživatelům spravovat zařízení prostřednictvím přidávání nových zařízení, jejich ověřování a zobrazování. Uživatelé mohou také importovat ověřená zařízení a finalizovat jejich evidenci.

### MainActivity
Aplikace se spouští na hlavní obrazovce (MainActivity), která obsahuje jednoduché menu se dvěma tlačítky rozvrženými pomocí LinearLayout.

První tlačítko slouží k přidání nového zařízení a otevírá aktivitu AddDeviceActivity.
Druhé tlačítko slouží k zobrazení všech evidovaných zařízení a otevírá aktivitu ViewDevicesActivity.

### AddDeviceActivity
Tato aktivita umožňuje uživatelům přidávat nová zařízení do databáze nebo přejít k ověřování a importování existujících zařízení.

Layout:

Layout je definován pomocí LinearLayout a obsahuje:

Tlačítko "Přidat více zařízení": otevře aktivitu AddMoreDeviceActivity.
Tlačítko "Ověřit a importovat zařízení": otevře aktivitu CheckAndFinalizeDevicesActivity.
Tlačítko "Zpět": vrací uživatele zpět do hlavního menu.


### AddMoreDeviceActivity
Po kliknutí na tlačítko "Přidat zařízení" je uživatel přesměrován na aktivitu, kde může přidat více zařízení najednou. Uživatelé zadávají údaje o zařízeních prostřednictvím formuláře, který je uložen do databáze.
Tato sekce umožňuje hromadné přidání zařízení s automatickým generováním unikátních kódů. Uživatel zadává základní informace jako prefix, počet zařízení, budovu, podlaží, místnost, popis, standard a provozní stav.

Načítání prefixu: Po zadání prefixu lze tlačítkem „Načíst pořadí“ získat další volné číslo a vygenerovat unikátní kód zařízení.

Hromadné přidání: Na základě zadaného prefixu a počtu zařízení se automaticky vytvoří a uloží unikátní kódy do databáze.

Validace: Ověřuje se vyplnění povinných polí – prefix, počet zařízení a standard. Při chybě se zobrazí upozornění.

Spinner: Nabízí výběr provozního stavu, například Chybí, Ukradeno nebo V provozu.

Databázová logika s helperem popsaným níže:
getLastNumberWithPrefix(prefix) vrací poslední číslo s prefixem.
insertAsset(values) ukládá data zařízení do databáze.

Storno: Tlačítkem „Storno“ se ukončí aktivita bez uložení dat.

### CheckAndFinalizeDevicesActivity
Tlačítko "Ověřit a importovat zařízení" spouští aktivitu CheckAndFinalizeDevicesActivity, kde jsou zařízení ověřena, zobrazena a připravena k finalizaci.

Obsahuje:

Textové pole TextView pro zobrazení stavu ověření.
Tlačítko "Finalizovat zařízení": uloží zařízení jako ověřená.
Tlačítko "Zpět": vrací uživatele na předchozí obrazovku.

Hlavní funkce:

Načte zařízení z databáze prostřednictvím Room frameworku.
Zkontroluje, zda všechna zařízení obsahují potřebná data, jako je platný kód zařízení a standard.
Informuje uživatele o případných nesrovnalostech pomocí textového pole statusTextView.
Finalizace zařízení:

Kliknutím na tlačítko "Finalizovat zařízení" jsou validní zařízení označena jako dokončená a uložena do databáze. Uživatel je informován pomocí zprávy Toast.

### Display Devices Activity
Tato aktivita zajišťuje zobrazení všech aktuálně evidovaných zařízení, která již prošla procesem uvedení do provozu.
Tato funkce poskytuje přehled zařízení uložených v databázi s možností filtrování podle budovy a standardu.

Seznam zařízení: Všechna zařízení jsou zobrazena v seznamu s detaily jako kód, budova, podlaží, místnost, popis, standard a stav.

Filtrování:

Výběrem budovy a standardu v příslušných Spinner prvcích lze zobrazit pouze odpovídající zařízení.
Pokud nejsou vybrány žádné filtry, zobrazí se všechna zařízení.
Spinner logika: Dynamicky načítá dostupné budovy a standardy z databáze a přidává možnost "Vyberte".

Ovládání:

Tlačítkem Filtruj se aplikují filtry.
Tlačítkem Zpět se vrací zpět na hlavní obrazovku.
Zobrazení: Pokud není nalezen žádný výsledek, zobrazí se upozornění.


### Prvky databáze

Třída AssetDatabaseHelper spravuje databázi aplikace. Zde jsou klíčové aspekty:

Konstanty:

DATABASE_NAME a DATABASE_VERSION: Název databáze a její verze.

TABLE_NAME a sloupce (COLUMN_*): Definice tabulky assets.

Nový sloupec COLUMN_IS_FINALIZED: Označuje finalizaci zařízení (0 = ne, 1 = ano).

Vytvoření tabulky (onCreate):

SQL příkaz vytvoří tabulku s klíčovými informacemi zařízení, jako jsou kód zařízení, budova, místnost, popis apod.

Aktualizace tabulky (onUpgrade):

Přidává nové sloupce při změně struktury databáze.

Základní operace:

insertAsset: Přidává nové zařízení do databáze.
finalizeDevice: Nastavuje zařízení jako dokončené.

Načítání dat:

getUnfinalizedDevices: Vrací seznam nedokončených zařízení.
getAllDevices: Vrací všechna zařízení.
getFilteredDevices: Filtruje zařízení podle budovy a standardu.

Pomocné funkce:

getDistinctValues: Vrací jedinečné hodnoty sloupce (např. seznam budov).
getLastNumberWithPrefix: Získává nejvyšší číslo zařízení s daným prefixem.
