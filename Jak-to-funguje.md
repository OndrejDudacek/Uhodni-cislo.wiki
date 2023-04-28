## Registrace
Tento kód se týká registračního formuláře v aplikaci UhodniCislo napsané v jazyce C# s využitím frameworku Windows Forms. 

V této části kódu se definuje třída "frmRegister", což je formulář pro registraci nového uživatele do aplikace. Formulář obsahuje několik položek, jako jsou tlačítka, textová pole a zaškrtávací políčka. 

V konstruktoru třídy se volá metoda "InitializeComponent()", která inicializuje všechny položky formuláře. 

Metoda "**btnClear_Click**" se volá po stisknutí tlačítka "**Clear**". Tato metoda vymaže textová pole pro zadání uživatelského jména, hesla a potvrzení hesla a nastaví kurzor do pole pro uživatelské jméno. 

Metoda "**btnRegister_Click**" se volá po stisknutí tlačítka "**Register**". Tato metoda nejprve kontroluje, zda jsou vyplněna všechna pole. Pokud některé pole chybí, zobrazí se chybové hlášení. Pokud jsou všechna pole vyplněna, metoda vytvoří přístup k Firestore databázi pomocí přihlašovacích údajů uložených v souboru "**uhodni-cislo-1f419338feb1.json**" a uloží nového uživatele do kolekce "users". Pokud se registrace úspěšně dokončí, zobrazí se informační hlášení. Pokud se hesla neshodují, zobrazí se chybové hlášení a textová pole se vymažou. 

Metoda "**checkbxShowPas_CheckedChanged**" se volá, když uživatel zaškrtnou nebo odškrtnou políčko "**Show password**". Pokud je políčko zaškrtnuto, metoda změní "PasswordChar" v textových polích na '\0', čímž se heslo zobrazí jako nezašifrovaný text. Pokud je políčko odškrtnuto, metoda změní "PasswordChar" zpět na '*'. 

Metoda "**backLogin_Click**" se volá po stisknutí tlačítka "**Back to login**". Tato metoda zavře registrační formulář a otevře formulář pro přihlášení. 

Celkově se tedy v této části kódu tvoří a zpracovává registrační formulář, získávají se přístupy k Firestore databázi a ukládají se noví uživatelé do databáze.

## Login
Tento kód obsahuje implementaci funkcionality pro přihlášení do aplikace a ověření hesla. Po kliknutí na tlačítko "**Login**" se provede ověření, zda jsou vyplněny oba textová pole pro uživatelské jméno a heslo. Pokud nejsou vyplněny, zobrazí se chybová zpráva. Pokud jsou obě pole vyplněny, tak se získají data z Firestore databáze. Pokud je uživatelské jméno nalezeno, ověří se, zda zadané heslo odpovídá heslu v databázi. Pokud heslo odpovídá, zobrazí se hlavní formulář aplikace "**frmUhodniCislo**" a přihlašovací formulář "**Login**" se skryje. Pokud heslo neodpovídá nebo uživatelské jméno není nalezeno, zobrazí se chybová zpráva. 

Dále je v kódu implementováno tlačítko "**Create account**", které zobrazí formulář pro registraci nového uživatele "**frmRegister**". Pokud je uživatel registrován, může se pomocí nově vytvořeného účtu přihlásit do aplikace. 

Kromě toho kód obsahuje metodu pro zobrazení/zakrytí hesla a metodu pro vymazání vstupních polí. Pro komunikaci s Firestore databází se používá knihovna "**Google.Cloud.Firestore**".

## Hra