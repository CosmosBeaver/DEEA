---
tags:
  - lab05
  - examen
  - comparatie
---

# Lab 05 — Comparație și Pregătire Examen Oral

← Înapoi la [[Lab 05 - Comparator cu Histerezis Inversor (Schema si Componente)]] | [[00_Cuprins_DEEA]]

Această notiță acoperă punctual **toate cele 4 cerințe ale Subiectului 3** din `Test_DEEA_Lab.pdf`!

---

## 1. Tabel Comparativ: `CH_I_O` (Nefixat) vs. `CH_I_F` (Fixat cu Zener)

| Caracteristică | a) `CH_I_O` (Niveluri nefixate) | b) `CH_I_F` (Niveluri fixate cu Zener) |
| :--- | :---: | :---: |
| **Poziția comutatorului `J3` (`Space`)** | **STÂNGA** (direct la pin `6` al AO `741`) | **DREAPTA** (după `R3 = 330 Ω` + `D1, D2` Zener) |
| **Ce stabilește $U_{OH}, U_{OL}$** | Saturația AO ($\approx \pm(V_{CC} - 1\text{ V})$) | Diodele Zener `BZV55-B8V2`: $\pm(U_{ZT} + U_D)$ |
| **Niveluri ieșire (Simulat / Teoretic)** | **$\pm 11,1\text{ V}$** / $\pm 11\text{ V}$ | **$\pm 8,7\text{ V}$** / $\pm 8,85\text{ V}$ |
| **Factor de reacție $\beta = \frac{R_1}{R_1+R_2}$** | $10/46 \approx 0,2174$ | $10/46 \approx 0,2174$ *(identic!)* |
| **Praguri basculare $U_{PH}, U_{PL}$ (Sim. / Teor.)** | **$\pm 2,4\text{ V}$** / $\pm 2,39\text{ V}$ | **$\pm 1,9\text{ V}$** / $\pm 1,92\text{ V}$ |
| **Lățimea histerezisului $\Delta U_H$** | **$4,8\text{ V}$** *(mai largă)* | **$3,8\text{ V}$** *(mai îngustă, dar stabilă!)* |
| **Stabilitate la variații alimentare / AO** | Slabă (depinde de $\pm 12\text{ V}$ și de cip) | **Foarte bună** (fixată de tensiunea Zener!) |

---

## 2. Checklist-ul Exact de Examen (`Test_DEEA_Lab.pdf` — Subiectul 3)

### Cerința 1: *Adăugarea instrumentelor (generator de funcții și osciloscop) în schemă*
- [ ] **`XFG1`**: `COM` la masă (GND), `+` la intrarea circuitului (nod `16` $\to$ `J2`).
- [ ] **`XSC1`**: **Ch A (`+`)** la **intrare** (nod `16`), **Ch B (`+`)** la **ieșire** (nod `9`, **după `J3`**), bornele `-` la GND.
- [ ] Verifici comutatoarele pentru **Inversor**: `J1` = **JOS** (`R1` la GND), `J2` = **SUS** (intrare la pinul `-`), `J3` = stânga (`CH_I_O`) sau dreapta (`CH_I_F`).

### Cerința 2: *Explicați pe scurt funcționarea circuitului de tip comparator*
- AO `741` este închis în **buclă de reacție pozitivă** (prin divizorul `R2 = 36 kΩ` / `R1 = 10 kΩ` conectat la borna **`+`**).
- Din cauza reacției pozitive, AO nu lucrează liniar, ci **comută brusc** între cele două stări extreme: nivel înalt ($U_{OH}$) și nivel scăzut ($U_{OL}$).
- Semnalul de intrare se aplică pe borna **`-`** (inversoare): când intrarea depășește pragul $U_{PH}$, ieșirea sare în jos ($U_{OL}$); când scade sub $U_{PL}$, ieșirea sare în sus ($U_{OH}$).

### Cerința 3: *Vizualizați pe osciloscop formele de undă ale semnalelor de intrare sinusoidal și triunghiular, succesiv, și ale semnalelor de ieșire*
- Setezi `XFG1` pe **Sinusoidal, `5 V`, `100 Hz`** $\to$ `XSC1` pe `Y/T` (`2 ms/Div`, `Ch A = 2` sau `5 V/Div`, `Ch B = 5 V/Div`, `DC`): arăți sinusoida (Ch A) și semnalul **dreptunghiular** (Ch B), măsori cu cursoarele $U_{PH} = +2,4\text{ V}$ și $U_{PL} = -2,4\text{ V}$ exact la fronturile verticale!
- Comuți `XFG1` pe **Triunghiular, `5 V`, `100 Hz`, `Duty Cycle = 50%`**: arăți din nou triunghiul la intrare și dreptunghiularul la ieșire, subliniind că **pragurile de comutare rămân identice** ($\pm 2,4\text{ V}$ la `CH_I_O`, $\pm 1,9\text{ V}$ la `CH_I_F`)!
- *(Bonus care impresionează profesorul!)* Apeși **`B/A`** pe osciloscop ca să arăți direct **bucla dreptunghiulară de histerezis**!

### Cerința 4: *Explicați ce rol are histerezisul circuitului — pragurile de basculare*
- **Rolul histerezisului**: oferă **imunitate la zgomot** (elimină comutările false/multiple când semnalul de intrare trece lent prin prag și are perturbații suprapuse) și asigură **fronturi de comutație ferme și rapide** datorită reacției pozitive.
- **Pragurile de basculare**: sunt două praguri distincte date de fracțiunea de reacție pozitivă $\beta = \frac{R_1}{R_1+R_2}$ aplicată nivelurilor de ieșire:
  - **$U_{PH} = \beta \cdot U_{OH}$** (prag superior — comutare $U_{OH} \to U_{OL}$ la **creșterea** lui $u_i$),
  - **$U_{PL} = \beta \cdot U_{OL}$** (prag inferior — comutare $U_{OL} \to U_{OH}$ la **scăderea** lui $u_i$).

---

## 3. Discurs „Model” de 1–2 Minute pentru Examenul Oral

> „Acest circuit este un **comparator de tensiune cu histerezis de tip inversor**, realizat cu AO `741` alimentat simetric la $\pm 12\text{ V}$ și închis într-o **buclă de reacție pozitivă** prin divizorul rezistiv `R1 = 10 kΩ`, `R2 = 36 kΩ` conectat la intrarea neinversoare (`+`). Semnalul de intrare de la generatorul de funcții `XFG1` (`5 V`, `100 Hz`) se aplică la intrarea inversoare (`-`) și îl vizualizăm pe Canalul A al osciloscopului, iar ieșirea pe Canalul B.
>
> Datorită reacției pozitive, ieșirea nu amplifică liniar, ci comută brusc între două niveluri stabile — $U_{OH}$ și $U_{OL}$ — transformând semnalul sinusoidal sau triunghiular de la intrare într-un **semnal dreptunghiular** de aceeași frecvență. Comutarea are loc la **două praguri diferite** (histerezis): când intrarea crește și atinge $U_{PH} = \beta U_{OH}$, ieșirea cade din $U_{OH}$ în $U_{OL}$; când intrarea scade și ajunge la $U_{PL} = \beta U_{OL}$, ieșirea revine la $U_{OH}$. Rolul histerezisului este de a **proteja circuitul împotriva zgomotului**, prevenind basculările false în jurul unui singur prag.
>
> Cu `J3` pe varianta fără limitator (`CH_I_O`), nivelurile sunt saturațiile AO ($\pm 11,1\text{ V}$), iar pragurile sunt $\pm 2,4\text{ V}$. Comutând `J3` pe limitatorul bilateral simetric cu cele două diode Zener `BZV55-B8V2` și `R3 = 330 Ω` (`CH_I_F`), fixăm stabil nivelurile la $\pm(U_{ZT}+U_D) \approx \pm 8,7\text{ V}$, iar pragurile se micșorează proporțional la $\pm 1,9\text{ V}$. Comutând osciloscopul pe modul `B/A`, putem vedea direct bucla dreptunghiulară de histerezis.”

---

## 4. Întrebări frecvente ale profesorului la oral (Autoverificare)

> [!question]- 1. Cum poți mări sau micșora lățimea buclei de histerezis ($\Delta U_H$) din schemă?
> Ai **două metode** (conform $U_P = \frac{R_1}{R_1+R_2} \cdot U_O$):
> 1. **Modifici factorul $\beta$**: dacă mărești `R1` (sau micșorezi `R2`), $\beta$ crește $\Rightarrow$ bucla de histerezis se **lărgește**!
> 2. **Modifici nivelurile $U_{OH}, U_{OL}$**: de ex., trecând pe limitatorul Zener (`CH_I_F`), $U_O$ scade de la $11,1\text{ V}$ la $8,7\text{ V}$ $\Rightarrow$ histerezisul se **îngustează** de la $4,8\text{ V}$ la $3,8\text{ V}$!

> [!question]- 2. Ce se întâmplă dacă deconectezi rezistorul `R2` (tai reacția pozitivă)?
> Dispare reacția pozitivă și histerezisul! Pinul `+` rămâne la $0\text{ V}$ (prin `R1`), deci circuitul devine un **comparator simplu (fără histerezis)** cu un singur prag la **$0\text{ V}$** — sensibil la zgomot!

> [!question]- 3. De ce în Lab 05 folosim frecvență joasă (`100 Hz`), iar în Lab 04 am folosit `1 kHz`?
> AO `741` are o viteză finită de variație a ieșirii (**Slew Rate** $SR = 0,5\text{ V}/\mu\text{s}$). Pentru a sări $22\text{ V}$ (de la $-11\text{ V}$ la $+11\text{ V}$) îi ia $\approx 44\ \mu\text{s}$. La `100 Hz` ($T = 10.000\ \mu\text{s}$), acest timp e neglijabil și fronturile arată perfect verticale; la frecvențe foarte mari (zeci de kHz), semnalul dreptunghiular s-ar deforma într-un trapez/triunghi!

> [!question]- 4. Care e diferența fundamentală între Lab 04 (Amplificator inversor) și Lab 05 (Comparator cu histerezis inversor), deși ambele folosesc `AO 741`?
> **Tipul reacției!** În Lab 04 reacția merge la pinul **`-` (reacție negativă)** $\Rightarrow$ funcționare **liniară** (sinusoidă $\to$ sinusoidă amplificată). În Lab 05 reacția merge la pinul **`+` (reacție pozitivă)** $\Rightarrow$ funcționare **neliniară / comutație** (sinusoidă/triunghi $\to$ semnal dreptunghiular cu histerezis)!
