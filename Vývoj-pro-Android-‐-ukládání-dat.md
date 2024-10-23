# Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

**SharedPreferences**

Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference. Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace. Hodí se pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.

**Internal Storage**

Ukládá data přímo do soukromého prostoru aplikace, který není přístupný jiným aplikacím. Je vhodný pro ukládání citlivých dat a nevyžaduje žádná oprávnění od uživatele. Výhodou je vysoká bezpečnost a omezený přístup pouze pro aplikaci, která data vytvořila.

**External Storage**

Umožňuje ukládat data na sdílené úložiště, jako je SD karta, což je vhodné pro média, která mohou být sdílena mezi aplikacemi. Uživatel musí udělit oprávnění k přístupu k tomuto úložišti.

**SQLite**

Je to relační databáze, která umožňuje ukládání strukturovaných dat pomocí tabulek a SQL dotazů. Vhodná pro složitější aplikace, které vyžadují práci s relacemi mezi daty.

**Room Database**

Je to abstrakce nad SQLite, která zjednodušuje práci s databází pomocí objektového mapování a podporuje LiveData. Výhodou je jednodušší implementace a správa dat.

**Content Providers**

Umožňují aplikacím sdílet data s ostatními aplikacemi přes URI a Content Resolver. Jsou užitečné pro sdílení kontaktů nebo mediálních souborů.

**DataStore**

Moderní úložiště pro malé množství dat, které nahrazuje SharedPreferences. Podporuje asynchronní práci a je vhodné pro ukládání uživatelských preferencí.

**Cloud-based storage**

Umožňuje ukládání dat na vzdálené servery, například pomocí Firebase. Vhodné pro zálohování a sdílení dat mezi zařízeními.