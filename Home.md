# Rezervační systém kina

## 1. Popis problému a zadání
Cílem projektu je vytvořit konzolovou aplikaci v jazyce C#, která simuluje rezervační systém kinosálu. Program řeší přehledné zobrazení volných a obsazených míst, správu uživatelských rezervací a průběžný výpočet tržeb.

### Hlavní funkce
* Vykreslení kinosálu (8 řad × 10 sedadel) s barevným rozlišením sedadel (volná, VIP, obsazená jiným divákem, vlastní rezervace).
* Možnost rezervovat libovolné volné sedadlo a rušit vlastní rezervace.
* Automatický výpočet statistik obsazenosti (včetně procent) a celkových tržeb podle typu sedadel (Klasik 200 Kč, VIP 350 Kč).
* Generování nového promítání s náhodnou počáteční obsazeností bez nutnosti ukončovat program.
* Plné ošetření uživatelských vstupů proti pádu programu (`int.TryParse` + kontrola rozsahů).

### Omezení aplikace
* Data jsou uložena pouze v operační paměti po dobu běhu programu (po ukončení aplikace se rezervace neukládají do souboru ani databáze).
* Rozměry sálu a ceny vstupenek jsou definovány jako proměnné přímo na začátku zdrojového kódu.

---

## 2. Rozbor řešení (algoritmizace)

### Datové struktury
Základem celého programu je dvourozměrné pole celých čísel `int[,] sal = new int[8, 10]`, kde první index představuje řadu (`0–7`) a druhý číslo sedadla (`0–9`). Poslední řada (index `7`) je vyhrazena jako VIP zóna.

Každá buňka pole nabývá jedné ze tří hodnot:
* `0` – volné sedadlo (zelená barva, v poslední řadě žlutá)
* `1` – sedadlo obsazené jiným divákem (červená barva, uživatel jej nemůže zrušit)
* `2` – sedadlo rezervované aktuálním uživatelem (azurová barva, uživatel jej může zrušit)

### Klíčové části kódu
* **Hlavní smyčka a menu:** Celý běh aplikace řídí cyklus `while (volba != 5)` a větvení `if / else if`. Díky tomu lze provádět libovolný počet akcí (včetně vygenerování nového promítání) bez nutnosti program ukončovat.
* **Ošetření vstupu (`int.TryParse`):** Každý číselný vstup (volba v menu, číslo řady i sedadla) se načítá v cyklu `while (!int.TryParse(...))` doplněném o kontrolu rozsahu (např. `volba < 1 || volba > 5`). Dokud uživatel nezadá platné celé číslo ve správném intervalu, program zobrazí červené upozornění a vyžádá si vstup znovu.
* **Práce s 2D polem:** Pro generování počáteční obsazenosti (30% šance pomocí `Random`), vykreslení sálu i výpočet statistik se pole prochází dvěma vnořenými cykly `for` (vnější pro řady `r`, vnitřní pro sedadla `s`). Tržba se počítá vždy z aktuálního stavu pole, takže se nemůže rozejít při přidávání či rušení míst.

### Vývojový diagram (hlavní smyčka)
```mermaid
flowchart TD
    A([Start programu]) --> B[Vytvoření 2D pole 8x10 a náhodné naplnění]
    B --> C[Vykreslení sálu a menu]
    C --> D[Načtení volby 1-5 přes TryParse]
    D --> E{Volba?}
    E -->|1| F[Rezervace sedadla: 0 -> 2]
    E -->|2| G[Zrušení rezervace: 2 -> 0]
    E -->|3| H[Výpočet statistik a tržeb]
    E -->|4| I[Vygenerování nového sálu]
    E -->|5| J([Konec programu])
    F --> C
    G --> C
    H --> C
    I --> C
```

---

## 3. Uživatelská příručka a ukázky běhu

### Ovládání
1. Po spuštění programu se zobrazí aktuální plánek kinosálu a hlavní menu.
2. Zadáním čísla `1` až `5` a potvrzením klávesou `Enter` zvolíte požadovanou akci.
3. Při rezervaci (`1`) nebo rušení (`2`) zadejte číslo řady (`1–8`) a následně číslo sedadla (`1–10`).
4. Po dokončení každé akce stiskněte klávesu `Enter` pro návrat do aktualizovaného menu.

### Ukázky běhu programu

**Hlavní obrazovka a vykreslený sál:**

<img width="386" height="499" alt="Snímek obrazovky 2026-12-23 101923" src="https://github.com/user-attachments/assets/033fe9fc-3f1c-4e73-91d4-9d60da045ba1" />

---

**Rezervace VIP sedadla:**

<img width="435" height="577" alt="Snímek obrazovky 2026-12-23 102137" src="https://github.com/user-attachments/assets/50d9938f-4b0e-44e1-aa42-23e2073fbc4e" />

---

**Aktualizovaný sál po rezervaci (azurové `[M]`):**

<img width="389" height="530" alt="Snímek obrazovky 2026-12-23 102210" src="https://github.com/user-attachments/assets/bb464f14-5ca1-4e40-9e5c-ca4ff7d5463e" />

---

**Výpis statistik a tržeb:**

<img width="388" height="592" alt="Snímek obrazovky 2026-12-23 102232" src="https://github.com/user-attachments/assets/472a32d8-3d86-448b-8d32-e32e77ad4972" />

---

**Ukázka zachycení chybného vstupu (text i číslo mimo rozsah):**

<img width="393" height="533" alt="Snímek obrazovky 2026-12-23 102255" src="https://github.com/user-attachments/assets/b42b524f-6ce8-4c2f-9ab5-d0c1924ac916" />
