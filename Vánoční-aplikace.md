# Android Vánoční Aplikace Wiki

Vítejte v dokumentaci k **Android Vánoční Aplikaci**! Tato aplikace byla vytvořena v jazyce Kotlin a nabízí dvě zábavné hry s vánoční tématikou: **Pexeso** a **Vánoční Kvíz**.

## Funkce
- **Dvě Aktivity:**
  - **Pexeso** (hra na paměť)
  - **Vánoční Kvíz**
- Sváteční design a tématika přizpůsobená vánoční atmosféře.
- Intuitivní hraní a systém bodování.

## Přehled aplikace
Aplikace je rozdělena do tří hlavních aktivit:

1. **Hlavní Aktivita:** Počáteční obrazovka aplikace, odkud lze spustit jednotlivé hry.
2. **Aktivita Pexeso:** Paměťová hra s mřížkou 3x3, která obsahuje 4 odpovídající páry a jednu kartu Grinche.
3. **Aktivita Kvíz:** Deset otázek na téma Vánoc s možností výběru z tří odpovědí.

---

## Popis her

### Pexeso
- **Mřížka:** 3x3 (4 páry a 1 karta Grinche).
- **Cíl:** Spárovat všechny páry a vyhrát hru.
- **Průběh hry:**
  - Hrač otáčí dvě karty najednou.
  - Pokud se karty shodují, zůstanou otočené.
  - Pokud se karty neshodují, po krátké prodlevě se otočí zpět obrazem dolů.
- **Podmínka vítězství:** Po spárování všech párů se zobrazí zpráva o vítězství.

#### Příklad logiky
```kotlin
// Pseudokód pro logiku spárování karet
if (firstCard.image == secondCard.image) {
    keepCardsFlipped()
} else {
    flipCardsBack()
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
│   ├── PexesoActivity.kt # Logika hry Pexeso
│   ├── QuizActivity.kt   # Logika Vánočního Kvízu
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
   git clone https://github.com/your-username/android-christmas-app.git
   ```
2. Otevřete projekt v Android Studiu.
3. Sestavte projekt pomocí Gradle.
4. Nasad’te na emulátor nebo zařízení s Androidem pro testování.

---

## Budoucí vylepšení
- Přidání dalších vánočních her do aplikace.
- Zavedení obtížnostních útravní pro Pexeso.
- Rozšíření Kvízu o další otázky.
- Implementace žebříčku nejlepších výsledků.

---

## Jak přispěvat
Uvítáme příspěvky! Neváhejte otevřít problémy nebo zaslat pull requesty s vylepšeními či novými funkcemi.

---

## Licence
Tento projekt je licencován pod [MIT Licencí](LICENSE).

---

## Kontakt
Pro dotazy nebo zpětnou vazbu prosím kontaktujte vývojáře na emailu your-email@example.com.
