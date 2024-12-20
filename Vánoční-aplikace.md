# Vánoční mobilní aplikace generující dárky a sníh

Aplikace "Vanocni_APPka" je jednoduchá vánoční mobilní aplikace. Uživatelé mohou zapnout či vypnout animaci sněhových vloček, které se plynule pohybují po celé obrazovce. Kromě toho aplikace obsahuje generátor nápadů na vánoční dárky, který zobrazuje náhodné tipy pro ty, kdo hledají inspiraci. Vizuálně je aplikace laděná do vánočního stylu, s barevným pozadím, vánočním stromkem a žlutými tlačítky.

Vytvoření layoutového souboru:

* V adresáři res/layout je již vytvořené základní UI s názvem activity_main.xml.

Použijeme <FrameLayout> jako kořenový element a nastavte vánoční pozadí pomocí atributu android:background="#B22222".
    
    <FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#B22222">

    </FrameLayout>

Tvorba pozadí aplikace - obrázek vánočního stromku (@drawable/christmas_tree), zarovnání nahoru a na střed.

    <ImageView
        android:id="@+id/decorImage"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/christmas_tree"
        android:layout_gravity="top|center_horizontal" />

Nový <FrameLayout> s ID @+id/snowContainer, kam se později vloží animace sněžení.

    <FrameLayout
        android:id="@+id/snowContainer"
        android:layout_width="match_parent"
        android:layout_height="match_parent" >

    </FrameLayout>

Vytvoření <LinearLayout> s orientací vertical a přidání tlačítek pro spuštění funkcí - obdržení dárku, přepínač počasí, moderátor a akcelerátor počasí.

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:orientation="vertical">

        <Button
            android:id="@+id/generateGiftButton"
            style="@style/VanoceButton"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Generuj dárek"
            android:textColor="@color/accent_green"/>

        <Button
            android:id="@+id/snowButton"
            style="@style/VanoceButton"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Přepínej počasí"
            android:textColor="#000000"/>

        <Button
            android:id="@+id/increaseSpeedButton"
            style="@style/VanoceButton"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Zrychli sněžení"
            android:textColor="#000000" />

        <Button
            android:id="@+id/decreaseSpeedButton"
            style="@style/VanoceButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Zpomal sněžení"
            android:textColor="#000000"/>

        <Button
            android:id="@+id/btnExit"
            style="@style/VanoceButton"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Ukonči vánoce"
            android:textColor="@color/background_red" />
    </LinearLayout>

Všechny prvky také provážeme s vytvořeným stylem btn v styles.xml.

    <?xml version="1.0" encoding="utf-8"?>

    <resources>
    <style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">
        <item name="android:windowBackground">@color/background_red</item>
        <item name="colorAccent">@color/accent_green</item>
        <item name="android:fontFamily">@font/pacifico</item>
        <item name="android:buttonStyle">@style/VanoceButton</item>
    </style>

    <style name="VanoceButton">
        <item name="android:backgroundTint">@color/gold</item>
        <item name="android:textColor">@color/snow_white</item>
        <item name="android:fontFamily">@font/pacifico</item>
    </style>
    </resources>

V rámci tvorby xml souborů vytvoříme šablony barev v colors.xml, které budou mít vánoční nádech.

    <?xml version="1.0" encoding="utf-8"?>
    <resources>
    <color name="background_red">#B22222</color>
    <color name="accent_green">#228B22</color>
    <color name="gold">#FFD700</color>
    <color name="snow_white">#FFFFFF</color>
    </resources>

# Tvorba řídící jednoky aplikace
Vytvoření třídy MainActivity. V metodě onCreate zavolejte super.onCreate(savedInstanceState) a nastavte rozložení pomocí setContentView(R.layout.activity_main).

    class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

Inicializace komponent. Vytvořte instanci SnowfallView, kterou přidáte do FrameLayout s ID snowContainer pomocí findViewById.
Nastavení posluchačů pro tlačítka:

Přidejte posluchače událostí pro tlačítko "sníh", které přepíná sněžení voláním snowView.toggleSnowing().
Pro tlačítko "generovat dárek" zavolejte metody getRandomGift() a getRandomChristmasQuote(), a poté zobrazte dialog pomocí showGiftDialog(gift, quote).
Nastavte posluchače pro tlačítka "zrychlit sněžení" a "zpomaliť sněžení", které volají metody snowView.increaseSpeed() a snowView.decreaseSpeed().
Vytvoření metody pro získání náhodného vánočního citátu:

Vytvořte metodu getRandomChristmasQuote(), která vrací náhodný citát z předdefinovaného seznamu vánočních citátů.
Vytvoření metody pro získání náhodného dárku:

Vytvořte metodu getRandomGift(), která vrací náhodný dárek z předdefinovaného seznamu dárků.
Vytvoření metody pro zobrazení dialogu:

Vytvořte metodu showGiftDialog(gift: String, quote: String), která zobrazuje dialog s názvem "Tenhle je pro tebe 🎁" a zprávou obsahující vybraný dárek a citát. Přidejte tlačítko pro zavření dialogu.


