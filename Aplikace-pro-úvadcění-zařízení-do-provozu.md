Popis aplikace:
Aplikace umožňuje uživatelům spravovat zařízení prostřednictvím přidávání nových zařízení, jejich ověřování a zobrazování. Uživatelé mohou také importovat ověřená zařízení a finalizovat jejich evidenci.

# MainActivity
Aplikace se spouští na hlavní obrazovce (MainActivity), která obsahuje jednoduché menu se dvěma tlačítky rozvrženými pomocí LinearLayout.

První tlačítko slouží k přidání nového zařízení a otevírá aktivitu AddDeviceActivity.
Druhé tlačítko slouží k zobrazení všech evidovaných zařízení a otevírá aktivitu ViewDevicesActivity.

# AddDeviceActivity
Tato aktivita umožňuje uživatelům přidávat nová zařízení do databáze nebo přejít k ověřování a importování existujících zařízení.
Layout:
Layout je definován pomocí LinearLayout a obsahuje:
Tlačítko "Přidat více zařízení": otevře aktivitu AddMoreDeviceActivity.
Tlačítko "Ověřit a importovat zařízení": otevře aktivitu CheckAndFinalizeDevicesActivity.
Tlačítko "Zpět": vrací uživatele zpět do hlavního menu.



### Přidání zařízení
Po kliknutí na tlačítko "Přidat zařízení" je uživatel přesměrován na aktivitu, kde může přidat více zařízení najednou. Uživatelé zadávají údaje o zařízeních prostřednictvím formuláře, který je uložen do databáze.
Ověření a import zařízení:
Tlačítko "Ověřit a importovat zařízení" spouští aktivitu CheckAndFinalizeDevicesActivity, kde jsou zařízení ověřena, zobrazena a připravena k finalizaci.

### CheckAndFinalizeDevicesActivity
Tato aktivita slouží k ověření správnosti dat zařízení a jejich finalizaci do evidence.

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

### ViewDevicesActivity
Tato aktivita zajišťuje zobrazení všech aktuálně evidovaných zařízení.

Layout:

Obsahuje:
RecyclerView pro zobrazení seznamu zařízení.
Tlačítko "Zpět": umožňuje návrat na hlavní menu.
Funkce:

Načítá zařízení z databáze a zobrazuje je v seznamu prostřednictvím adaptéru DeviceAdapter.
Umožňuje uživatelům vidět detailní informace o jednotlivých zařízeních, jako je název zařízení, kód a standard.
Databáze
Aplikace používá knihovnu Room pro práci s lokální databází.

Třídy:

DeviceDatabase.kt:

Definuje databázovou třídu pomocí Room frameworku.
Obsahuje entitu Device a verzi databáze.
Device.kt:

Reprezentuje tabulku v databázi pojmenovanou "devices".
Obsahuje sloupce jako id, deviceName, deviceCode a standard.
DeviceDao.kt:

Data Access Object (DAO) pro práci s tabulkou devices.
Obsahuje metody:
insertDevice: Přidání nového zařízení.
getAllDevices: Načtení všech zařízení.
deleteDeviceById: Smazání konkrétního zařízení podle ID.
finalizeDevice: Označení zařízení jako dokončené.
