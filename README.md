# ARCANEA — Edycja 3

Zestaw modów i konfiguracja serwera **Space Engineers** dla serwera Arcanea, Edycja 3.

🔗 **Kolekcja modów na Steam Workshop:** [Arcanea Edycja 3](https://steamcommunity.com/workshop/filedetails/?id=2429490168)

> **Wskazówka:** Mody warto trzymać osobno — jeśli jeden ulegnie awarii, pozostałe nadal działają. Są tworzone niezależnie od siebie.

---

## 📦 Wdrożone mody

### 1. ARCANEA 2187 — Mod Serwerowy

Zawiera unikalny **Skybox** wspierający narrację RP. Lokalizacja systemu oparta jest na prawdziwym umiejscowieniu w naszym wszechświecie i rekonstruuje widok z **Galaktyki Trójkąta (Triangulum Galaxy)**.

**Zmiany:**
- Nowe prędkości statków zależne od ich wielkości
- Zmiany w generowaniu asteroid
- Ustandaryzowane wartości niektórych przedmiotów sprzedawanych przez stacje NPC

> ⚠️ **Uwaga:** Z tego moda należy usunąć plik `VoxelMaterials_asteroids`, gdyż w przyszłości może kolidować z modem *Arcanea Resources Mod*. Na chwilę obecną jest on nadpisywany przez odpowiednią kolejność wczytywania modów.

---

### 2. Arcanea Resources Mod

Wprowadza zmiany w generatorze surowców oraz drobne zmiany w ekonomii.

**Rozmieszczenie surowców:**

| Lokacja | Surowce |
|---|---|
| Ziemia | Wszystko poza platyną, uranem i złotem |
| Księżyc | Platyna, kobalt, złoto (mało), lód na biegunach |
| Alien | Wszystko poza srebrem i platyną; uran — dosyć głęboko i nie tak dużo |
| Europa | Wyłącznie lód |
| Asteroidy | Żelazo, nikiel, krzem |

**Ekonomia:**
- Nie można kupić od NPC sztabek oraz rudy platyny, srebra, złota ani uranu
- Nie można kupić przedmiotów i komponentów zawierających platynę, uran ani złoto
- Powyższe ograniczenia **nie dotyczą** pojazdów i statków
- Nadal można sprzedawać wszystko oraz kupować statki i pojazdy

---

### 3. Arcanea Respawn Mod

Respawn Pod wyłącznie na Ziemi. Zmodyfikowana wersja poda zawiera:
- LCD z ważnymi informacjami
- 6 dodatkowych magazynków
- 10 medkitów
- 10 powerkitów

---

### 4. Arcanea Stations

Dodaje **3 stacje** stworzone przez graczy Arcanei do puli prefabów oraz nową frakcję NPC — **TAU Traders**.

**GPS stacji:**
```
GPS:Stacja Terra:717528.23:-449446.39:-478228.46:#FF75C9F1:
GPS:Stacja Pas:-248505.37:26263.92:-12873.72:#FF75C9F1:
GPS:Stacja Centrum:0:0:0:#FF75C9F1:
```

---

### 5. Arcanea Limits Fix

Łączy limity bloków w następujący sposób:
- Assemblery / Industrial Assemblery → jeden wspólny limit
- Rafinerie / Industrial Rafinerie → jeden wspólny limit
- Sortery / Industrial Sortery → jedna osobna grupa

---

## 🌌 Układ słoneczny

Zbiorowisko asteroid obok centrum układu to w rzeczywistości pas asteroid złożony z ręcznie wklejonych asteroid uranu, złota i magnezu. Asteroidy te podlegają czyszczeniu voxeli i w związku z tym się regenerują.

---

## ⚙️ Ustawienia serwera

| Ustawienie | Wartość | Opis |
|---|---|---|
| Limit świata | 5 000 km średnicy | Po wyjściu poza limit gracz otrzymuje ostrzeżenie, statek znika, postać ginie. Nie można wykonać skoku jump drive'em poza granicę. |
| Gęstość asteroid | 0.05 (z 0.35) | Asteroidy oddalone od siebie o ~40 km |
| Głowy rotorów, advanced rotorów i pistonów | Usunięte z limitów | Bloki te są używane dekoracyjnie (także przez NPC). Brak limitu na głowy nie wpływa na limit funkcjonalnych części. |

Każdy Respawn Pod posiada informację o limicie świata oraz GPS centrum.

Pozostałe ustawienia bez zmian — zgodnie z konfiguracją poprzedniej edycji Arcanei.

---

## 💾 Pliki świata

Dołączone są dwa pliki save:

| Plik | Opis |
|---|---|
| `[PL] Galaktyka TriangulumAE` | Świat z wygenerowaną ekonomią i stacjami z moda Arcanea Stations |
| `[PL] Galaktyka TriangulumBE` | Świat z **wyłączoną** ekonomią, bez stacji Arcanea Stations — zapasowy na wypadek problemów z ekonomią lub konieczności restartu |

> **Uwaga:** Oba save'y posiadają identyczny zestaw pozostałych modów i ten sam układ słoneczny. Różni je wyłącznie ekonomia (frakcje i stacje NPC można wygenerować tylko raz per save).

---

## 🚀 Instrukcja instalacji

1. Wyczyść folder `Torch/Instance/Saves`
   > Przenieś obecne save'y w bezpieczne miejsce w celach archiwalnych.
2. Wklej odpowiedni folder save'a.
3. Uruchom Torcha.
4. Wejdź w **Configuration**, wybierz świat z listy i kliknij **Import World Config**.
5. Sprawdź zakładkę **Mody** — upewnij się, że wszystkie 4 mody są na liście.
6. Uruchom świat.

### Alternatywny bezpieczny respawn

Ze względu na to, że bloki należące do NPC mają ustawione *Share with my faction* (co jest nadpisywane przy resetowaniu stacji), bezpieczny respawn na stacji nie mógł zostać zrealizowany standardowo. Przygotowany został oddzielny grid do wklejenia po starcie serwera.

🔗 [Link do gridu na Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2433380137)

---

## ⚠️ Znane problemy

- **Unikalne oferty handlowe** — stworzenie unikalnych ofert wymagałoby dodatkowego moda do ekonomii oraz więcej prefabów. Na chwilę obecną TAU Traders pozostaje standardową frakcją NPC typu Traders.

---

## 👥 Autorzy

**Opracował:** Dizzy  
**Pomoc w realizacji:** aktg.pl, Tyberiasz i inni
