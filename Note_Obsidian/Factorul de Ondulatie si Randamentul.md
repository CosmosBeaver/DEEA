---
tags:
  - baza-teoretica
  - redresare
---

# Factorul de Ondulație ($r$) și Randamentul ($\eta$)

← Înapoi la [[00_Cuprins_DEEA]]

## 1. Factorul de ondulație ($r$) — „Cât de curat e DC-ul?”

**Factorul de ondulație ($r$)** măsoară cât de mare este componenta alternativă nedorită (ondulația) față de componenta continuă utilă ($U_O$):

$$r = \frac{U_{oef\sim}}{U_O}$$

> [!tip] Regula de aur
> **Cu cât $r$ este mai MIC (cât mai aproape de $0$), cu atât redresarea și filtrarea sunt mai BUNE!**
> - O baterie ideală (DC pur) are $r = 0$.
> - Un redresor bialternanță **fără filtru** are $r \approx 0,48$ (aproape 50% ondulație — inacceptabil pentru electronică!).
> - Cu un [[Condensatorul si Filtrul Capacitiv|filtru capacitiv]] bun (`C2_R1`), $r$ scade la **$0,00025$** (0,025%!).

---

## Cum calculăm $r$ în cele două situații din Lab 03

### A. Fără filtru capacitiv (`RB_PM_OO`, `RB_PM_R1`)
- **Din citirile [[Multimetrul (XMM1)|multimetrului]]**:
$$r = \frac{U_{oef\sim}}{U_O}$$
- **Formula teoretică generală** (folosind valoarea efectivă totală $U_{oef} = U_{om}/\sqrt{2}$):
$$r = \sqrt{\left(\frac{U_{oef}}{U_O}\right)^2 - 1} \approx 0,48$$
- **Aproximare din osciloscop** (folosind $U_{o\sim vv}$):
$$r \approx \frac{U_{o\sim vv}}{2\sqrt{2} \cdot U_O} = \frac{U_{o\sim vv}}{2 \cdot 1,41 \cdot U_O}$$

### B. Cu filtru capacitiv (`RB_PM_C1_R2`, `RB_PM_C2_R1`)
Aici ondulația are formă de **triunghi / dinți de fierăstrău** (pentru care valoarea efectivă este $\frac{U_{vv}}{2\sqrt{3}}$, cu $\sqrt{3} \approx 1,73$):
- **Din citirile osciloscopului**:
$$r = \frac{U_{o\sim vv}}{2\sqrt{3} \cdot U_O} = \frac{U_{o\sim vv}}{2 \cdot 1,73 \cdot U_O}$$
- **Formula teoretică (predicția)** în funcție de parametrii circuitului ($f = 50\text{ Hz}$ este frecvența **de la intrare**!):
$$r = \frac{1}{4\sqrt{3} \cdot f \cdot C \cdot R_L} \approx \frac{1}{4 \cdot 1,73 \cdot f \cdot C \cdot R_L}$$

De aici se vede clar matematic: **dacă mărim $C$ sau $R_L$, factorul de ondulație $r$ scade invers proporțional!**

Din $r$ teoretic se determină apoi și restul predicțiilor cu filtru:
$$U_O = \frac{U_{sm}}{1 + \sqrt{3}\cdot r}, \qquad U_{o\sim vv} = \frac{U_O}{2f \cdot C \cdot R_L}, \qquad U_{om} = U_O + \frac{U_{o\sim vv}}{2}$$

---

## 2. Randamentul redresării ($\eta$)

Randamentul arată ce fracțiune din puterea totală debitată de sursă se transformă în **putere utilă de curent continuu** pe sarcina $R_L$ (restul pierzându-se pe rezistența dinamică $r_d$ a [[Dioda Semiconductoare|diodelor]] și în componenta ondulatorie):

$$\eta = \frac{P_{DC}}{P_{total}} = \frac{I_O^2 \cdot R_L}{I_{oef}^2 \cdot (R_L + 2r_d)}$$

- Pentru redresorul bialternanță ideal fără filtru ($r_d = 0$), randamentul maxim teoretic este $\eta_{max} = \left(\frac{2\sqrt{2}}{\pi}\right)^2 \approx 0,81$ ($81\%$).
- În Lab 03 (`RB_PM_R1`, $R_1 = 10\text{ k}\Omega$), cu diode reale ($r_d \approx 237\ \Omega$), obținem $\eta = 0,76$ ($76\%$).

---

## Cum spui la oral
> „Factorul de ondulație $r = U_{oef\sim} / U_O$ arată cât de bine este netezită tensiunea de ieșire: cu cât e mai mic, cu atât tensiunea e mai aproape de un curent continuu pur. Fără filtru este în jur de $0,49$, iar cu filtru capacitiv scade invers proporțional cu produsul $R_L \cdot C$ (formula $r = \frac{1}{4\sqrt{3}fCR_L}$).”

---

## Legături utile
- Valorile care intră în formule: [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]
- Comparația numerică pe toate 4 variantele: [[Lab 03 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- Ce frecvență $f$ se introduce în formula teoretică $r = \frac{1}{4\sqrt{3} \cdot f \cdot C \cdot R_L}$?
> Frecvența semnalului **de la intrare**, adică **$f = 50\text{ Hz}$**! Factorul `4` de la numitor ține deja cont de faptul că redresorul bialternanță dublează frecvența la $2f = 100\text{ Hz}$.

> [!question]- De ce în formula lui $r$ cu filtru apare $\sqrt{3} \approx 1,73$ în loc de $\sqrt{2} \approx 1,41$?
> Pentru că semnalul de ondulație cu filtru capacitiv are formă apropiată de o **undă triunghiulară (dinți de fierăstrău)**, iar pentru o undă triunghiulară raportul dintre amplitudine și valoarea efectivă este $\sqrt{3}$ (nu $\sqrt{2}$ ca la sinusoidă).
