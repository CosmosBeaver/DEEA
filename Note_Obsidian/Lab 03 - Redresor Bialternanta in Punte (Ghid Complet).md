---
tags:
  - lab03
  - multisim
  - examen
---

# Lab 03 — Redresor Bialternanță în Punte (Ghid Complet)

← Înapoi la [[00_Cuprins_DEEA]]

Aceasta este harta circuitului studiat în `Lab.03_Redresor bialternanta in punte.pdf` și cerut la **Subiectul 1** din `Test_DEEA_Lab.pdf`.

---

## 1. Componentele schemei din Multisim (Fig. 1)

- **Sursa AC (`V1`)**: tensiune sinusoidală cu valoarea de vârf **$U_{sm} = 16,97\text{ V}$** (echivalentul lui $U_s = 12\text{ V}$ ( 12V * sqrt(2) ) efectiv — vezi [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]), frecvența **$50\text{ Hz}$**, faza inițială $0^\circ$. Rămâne neschimbată în toate cele 4 variante!
- **Puntea redresoare (`PM 1B4B42`)**: integrat cu 4 [[Dioda Semiconductoare|diode]] în configurație [[Redresare si Puntea Redresoare (Graetz)|punte Graetz]].
- **Instrumentele**:
  - [[Osciloscopul (XSC1)]] — Canal A conectat direct la ieșirea punții (pin `2` și pin `3`/masă).
  - [[Multimetrul (XMM1)]] — conectat în paralel cu ieșirea punții (pin `2` și pin `3`/masă).
- **Condensatoarele de filtrare**: `C1 = 100 μF` (capacitate mică) și `C2 = 1000 μF` (capacitate mare) — vezi [[Condensatorul si Filtrul Capacitiv]].
- **Rezistențele de sarcină**: `R1 = 10 kΩ` (sarcină mică / curent mic) și `R2 = 1 kΩ` (sarcină mare / curent mare) — vezi [[Rezistorul si Rezistenta de Sarcina]].
- **4 Comutatoare**: `K0` (`Space`), `K1` (`A`), `K2` (`B`), `K3` (`C`) — permit comutarea rapidă între cele 4 topologii fără a redesena circuitul!

---

## 2. Principii critice de conectare în Multisim (Subiectul 1 — cerința 1!)

La examen ți se cere: *„Adăugarea punții redresoare PM 1B4B42 și a instrumentelor (osciloscop și multimetru) la circuit”*. Ține minte aceste **3 reguli de aur**:

1. **Pinii punții `1B4B42`**:
   - **Pinii AC** (`4` stânga și `1` dreapta — acolo unde se întâlnește un anod cu un catod) → se conectează la cele două borne ale sursei **`V1`**.
   - **Pinul `+` DC** (`2`, sus — unde intră ambele vârfuri/catozi ai diodelor superioare) → merge spre **`XSC1` (Ch A `+`)**, **`XMM1` (`+`)** și spre intrarea comutatorului **`K0`**.
   - **Pinul `-` DC** (`3`, jos — unde ies anozii diodelor inferioare) → se leagă la **masa circuitului (GND)**, împreună cu `-` de la `XSC1`, `-` de la `XMM1`, și capetele de jos ale lui `C1`, `C2`, `R1`, `R2`.
2. **NU pune masă (GND) la sursa `V1`!**
   > [!danger] Greșeală clasică în Multisim!
   > Sursa `V1` trebuie să rămână **flotantă** (conectată doar între pinii AC ai punții, fără fir la GND). Dacă legi un capăt al lui `V1` la GND și ai deja pinul `3` al punții la GND, vei **scurtcircuita** o diodă din punte pe una dintre semialternanțe și circuitul nu va mai redresa bialternanță!
3. **Unde legi instrumentele?**
   - Conectează `XSC1` și `XMM1` **înainte de `K0`** (direct la pinul `2` al punții), astfel încât să poți măsura tensiunea de ieșire și atunci când `K0` este deschis (**în gol**)!

---

## 3. Schema logică a celor 4 comutatoare

```text
  Pin 2 (+) --+--> [XSC1 Ch A] & [XMM1]
              |
              +---[ K0 (Space) ]---+---[ K2 (B) ]---[ K3 (C) ]---+---> 1: C1 (100 uF) -> GND
                                   |                             +---> 2: C2 (1000 uF) -> GND
                                   |
                                   +----------------[ K1 (A) ]---+---> 1: R1 (10 kOhm) -> GND
                                                                 +---> 2: R2 (1 kOhm) -> GND
```

| Varianta | Denumire      |  K0 (`Space`)   |    K2 (`B`)     | K3 (`C`) | K1 (`A`) | Ce conectează la ieșire                                       |
| :------- | :------------ | :-------------: | :-------------: | :------: | :------: | :------------------------------------------------------------ |
| **a)**   | `RB_PM_OO`    | **0** (deschis) |        —        |    —     |    —     | Nimic (**în gol**)                                            |
| **b)**   | `RB_PM_R1`    | **1** (închis)* | **0** (deschis) |    —     |  **1**   | Doar **$R_1 = 10\text{ k}\Omega$** (fără filtru)              |
| **c)**   | `RB_PM_C1_R2` | **1** (închis)  | **1** (închis)  |  **1**   |  **2**   | **$C_1 = 100\ \mu\text{F}$** + **$R_2 = 1\text{ k}\Omega$**   |
| **d)**   | `RB_PM_C2_R1` | **1** (închis)  | **1** (închis)  |  **2**   |  **1**   | **$C_2 = 1000\ \mu\text{F}$** + **$R_1 = 10\text{ k}\Omega$** |

> [!warning] Mică eroare de tipar în PDF-ul laboratorului!
> În PDF la punctul `b) RB_PM_R1` este scris `(K0 = 0; K1 = 1; K2 = 0)`, dar uitându-ne pe schema din Fig. 1, `K0` este comutatorul general care separă puntea de ramurile cu `K2` și `K1`. Pentru a conecta efectiv rezistența `R1` în Multisim, **`K0` trebuie să fie închis (`K0 = 1`)**, iar `K2` deschis (`K2 = 0`) ca să nu intre condensatoarele!

---

## 4. Continuă studiul Lab 03
1. Fără filtru (în gol și în sarcină): [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)]]
2. Cu filtru capacitiv (capacitate mică vs mare): [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]]
3. Tabel comparativ & simulare examen oral: [[Lab 03 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- De ce am conectat osciloscopul și multimetrul în stânga lui `K0`, și nu în dreapta lui `K0`?
> Pentru ca atunci când `K0` este deschis (`RB_PM_OO`, funcționare în gol), instrumentele să rămână conectate la ieșirea punții și să poată măsura tensiunea în gol!

> [!question]- Ce se întâmplă dacă legăm borna `-` a sursei `V1` la aceeași masă (GND) cu pinul `3` al punții?
> Se scurtcircuitează dioda dintre pinul `1` și pinul `3`, ceea ce distorsionează sau anulează o semialternanță (și poate produce curenți enormi în simulare). Sursa `V1` trebuie lăsată flotantă față de masa ieșirii!
