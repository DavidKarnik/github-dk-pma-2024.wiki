# Android Vánoční Aplikace Wiki

Tato aplikace byla vytvořena v jazyce Kotlin a nabízí dvě hry s vánoční tématikou: **Pexeso** a **Vánoční Kvíz**.

## Funkce
- **Dvě Aktivity:**
  - **Pexeso** (hra na paměť)
  - **Vánoční Kvíz**
- Sváteční design a tématika přizpůsobená vánoční atmosféře.
- Intuitivní hraní a systém bodování.

## Přehled aplikace
Aplikace je rozdělena do tří hlavních aktivit:

1. **Hlavní Aktivita:** Počáteční obrazovka aplikace, odkud lze spustit jednotlivé hry.
2. **Aktivita Pexeso:** Paměťová hra s mřížkou 3x3, která obsahuje 4 páry a jednu kartu Grinche.
3. **Aktivita Kvíz:** Deset otázek na téma Vánoc s možností výběru ze tří odpovědí.

---

## Popis her

### Pexeso
- **Mřížka:** 3x3 (4 páry a 1 karta Grinche).
- **Cíl:** Najít všechny páry a tím vyhrát hru.
- **Průběh hry:**
  - Hráč otáčí vždy dvě karty.
  - Pokud se karty shodují, zůstanou otočené.
  - Pokud se karty neshodují, po krátké prodlevě se otočí zpět obrazem dolů.
- **Podmínka vítězství:** Po spárování všech párů se zobrazí zpráva o vítězství.

#### Příklad logiky
```kotlin
// Část kódu pro logiku spárování karet
    private fun checkMatch() {
        val firstTile = flippedTiles[0]
        val secondTile = flippedTiles[1]

        if (firstTile.background.constantState == secondTile.background.constantState) {
            revealedTiles.add(firstTile)
            revealedTiles.add(secondTile)
            Toast.makeText(this, "Pár nalezen!", Toast.LENGTH_SHORT).show()
        } else {
            firstTile.setBackgroundResource(R.drawable.tile_back)
            secondTile.setBackgroundResource(R.drawable.tile_back)
        }

        flippedTiles.clear()
    }
```

### Vánoční Kvíz
- **Otázky:** 10 otázek s vánoční tématikou a zajímavostmi.
- **Možnosti:** Každá otázka má 3 možné odpovědi:
  - 1 správná odpověď
  - 2 špatné odpovědi
- **Bodování:** Sleduje počet správných a špatných odpovědí.
- **Závěrečná obrazovka:** Poskytne shrnutí výsledků (např. "Získal/a jste X/10 správně!").

#### Příklad formátu otázky
```kotlin
Otázka: "Jaké je tradiční vánoční jídlo v České republice?"
Možnosti:
1. Pečený krocan
2. Ryba a bramborový salát (Správná odpověď)
3. Hovězí Wellington
```

---

## Struktura aplikace

### Rozložení složek
```plaintext
src/
├── main/
│   ├── MainActivity.kt   # Hlavní menu
│   ├── ImageGameActivity.kt # Logika hry Pexeso
│   ├── QuizGameActivity.kt   # Logika Vánočního Kvízu
│   ├── TileAdapter.kt   # Adaptér pro vykreslení recyclerview v main aktivitě
├── resources/
│   ├── drawable/         # Obrázky a grafické prvky
│   ├── layout/           # XML soubory pro rozvržení UI
│   ├── values/           # Texty, barvy, rozměry
```

### Klíčové závislosti
- **Kotlin:** Hlavní programovací jazyk.
- **Android SDK:** Pro správu UI a životního cyklu aplikace.
- **XML Layouts:** Pro definování uživatelského rozhraní.

---

## Jak aplikaci sestavit

1. Klonujte repozitář:
   ```bash
   git clone https://github.com/DavidKarnik/github-dk-pma-2024.git
   ```
2. Otevřete projekt v Android Studiu.
3. Sestavte projekt pomocí Gradle.
4. Nasad’te na emulátor nebo zařízení s Androidem pro testování.

---

## Budoucí vylepšení
- Přidání dalších vánočních her do aplikace. <- lehké přidání pomocí templatu, který jsem vytvořil
- Zavedení obtížnostních úrovní pro Pexeso (rozšíření).
- Rozšíření Kvízu o další otázky.
- Implementace žebříčku nejlepších výsledků. <- možná on-line databáze

---

## Licence
Tento projekt je licencován pod [MIT Licencí](LICENSE).
