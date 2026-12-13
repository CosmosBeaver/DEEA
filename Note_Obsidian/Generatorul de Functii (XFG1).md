---
tags:
  - baza-teoretica
  - instrument
  - multisim
---

# Generatorul de Funcții (`XFG1`)

← Înapoi la [[00_Cuprins_DEEA]]

Generatorul de funcții (`XFG1`) este o **sursă de semnal alternativ reglabilă**, folosită în Lab 04 și Lab 05 pentru a injecta un semnal de test (sinusoidal, triunghiular sau dreptunghiular) la intrarea circuitului.

---

## 1. Principii de conectare în Multisim

`XFG1` are 3 borne: **`+`**, **`COM`** (comun/masă) și **`-`**.

> [!important] Regula de conectare standard (Lab 04 și Lab 05)
> - Borna **`COM`** → la **masa circuitului (GND)**.
> - Borna **`+`** → la **intrarea circuitului** (nodul `9` în [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)|schema ta de Lab 04]], în locul sursei DC `V1`!).
> - Borna **`-`** → rămâne **neconectată** (în mod normal nu o folosim, decât dacă vrem semnal inversat sau amplitudine dublă între `+` și `-`).

---

## 2. Setările esențiale ale generatorului

1. **Forma de undă (*Waveform*)**:
   - **Sinusoidală** (`~`) — folosită în **Lab 04** (și prima parte din Lab 05).
   - **Triunghiulară** (`/\`) — folosită în **Lab 05** (pentru comparator).
   - **Dreptunghiulară** — folosită pentru teste de comutație/răspuns tranzitoriu.
2. **Frecvența (*Frequency*)**:
   - În Lab 04: **`1 kHz`** (perioada $T = 1\text{ ms}$, deci pe [[Osciloscopul (XSC1)|osciloscop]] cu `Timebase = 200 μs/Div`, o perioadă ocupă exact **5 diviziuni**!).
   - De ce $1\text{ kHz}$? Pentru că este cu mult în interiorul [[Parametri Reali ai AO (Offset, Saturatie, Banda de Trecere)|benzii de trecere]] a AO `741` ($\sim 316 - 330\text{ kHz}$), deci amplificarea este constantă și fără distorsiuni de frecvență.
3. **Amplitudinea (*Amplitude*)**:
   - În Multisim, câmpul `Amplitude` al `XFG1` setează **valoarea de vârf ($U_{im}$, adică `Vp`)** față de $0\text{ V}$ (între `COM` și `+`).
   - În Lab 04: **`10 mVp`** (10 mV amplitudine $\Rightarrow 20\text{ mV}$ vârf-la-vârf). Poți testa și cu amplitudini mai mari (de ex. $1\text{ Vp}$), atâta timp cât rămâi sub limita de saturație ($\pm 5\text{ V}$ la inversor, $\pm 3,3\text{ V}$ la neinversor)!
4. **Offset (`0 V`)** și **Duty Cycle (`50%`)**: se lasă la valorile implicite.

> [!warning] Atenție în schema ta de Lab 04 (`Schema_Lab04.png`)!
> În screenshot, `XFG1` este pus lângă circuit cu `COM` legat la masă, dar **`+` este deconectat**, iar la intrare (nodul `9`) e conectată sursa DC `V1 = 12V` (folosită pentru `DC Sweep`).
> **La examen, ca să vezi sinusoidele pe osciloscop**: deconectezi `V1` de la nodul `9` și legi **`+` de la `XFG1`** la nodul `9`!

---

## Cum spui la oral
> „Generatorul de funcții `XFG1` aplică la intrarea amplificatorului un semnal sinusoidal de test (cu `COM` la masă și borna `+` la intrarea circuitului), setat la o amplitudine de $10\text{ mV}$ și frecvența de $1\text{ kHz}$ — frecvență aflată mult în banda de trecere a amplificatorului, pentru a observa amplificarea ideală fără atenuare.”

---

## Legături utile
- Unde vizualizezi semnalul generat: [[Osciloscopul (XSC1)]]
- Semnal sinusoidal și amplitudine: [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]
- Conectarea în schema ta: [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]]

---

## Autoverificare

> [!question]- Ce se întâmplă dacă legi borna `+` a lui `XFG1` la nodul `9` FĂRĂ să deconectezi mai întâi sursa `V1 = 12V`?
> Vei avea două surse ideale de tensiune conectate direct în paralel pe același nod, ceea ce produce o eroare de simulare în Multisim (sau un scurtcircuit între surse). `V1` și `XFG1` se folosesc **pe rând**!

> [!question]- Dacă `XFG1` este setat pe $f = 1\text{ kHz}$ și `Amplitude = 10 mVp`, ce amplitudine vârf-la-vârf are semnalul de intrare pe osciloscop?
> $U_{i,vv} = 2 \cdot U_{im} = \mathbf{20\text{ mV}}$ (oscilează între $-10\text{ mV}$ și $+10\text{ mV}$), iar perioada este $T = 1/1000\text{ Hz} = \mathbf{1\text{ ms}}$.
