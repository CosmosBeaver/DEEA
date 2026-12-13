---
tags:
  - baza-teoretica
  - ao
  - lab05
---

# Comparatorul cu Histerezis și Reacția Pozitivă (Trigger Schmitt)

← Înapoi la [[00_Cuprins_DEEA]]

## 1. Ce este un Comparator de tensiune?
În [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)|Lab 04]] am folosit [[Amplificatorul Operational (AO 741)|AO 741]] cu **reacție negativă** ca să amplifice **liniar** (o sinusoidă rămâne sinusoidă).
În **Lab 05** folosim același `741` ca **comparator** — un circuit neliniar care **compară** tensiunea de intrare $u_i$ cu o tensiune de prag și răspunde **binar**, sărind brusc în una din cele **2 stări de saturație**:
- **Nivel înalt ($U_{OH}$, *High*)**: $\approx +11,1\text{ V}$ (sau $+8,7\text{ V}$ cu limitator Zener)
- **Nivel scăzut ($U_{OL}$, *Low*)**: $\approx -11,1\text{ V}$ (sau $-8,7\text{ V}$ cu limitator Zener)

Pe scurt: **un comparator transformă un semnal analogic variabil (sinusoidal sau triunghiular) într-un semnal DREPTUNGHIULAR!**

---

## 2. Problema comparatorului simplu (fără histerezis)
Un comparator simplu (în buclă deschisă, fără reacție) are un **singur prag** (de ex. $0\text{ V}$):
- Dacă semnalul de intrare are chiar și un mic **zgomot electric** suprapus peste el când trece încet prin $0\text{ V}$, tensiunea trece de mai multe ori peste și sub $0\text{ V}$ în câteva microsecunde $\Rightarrow$ **ieșirea „tremură” (comutări false multiple!)**.

---

## 3. Soluția: Reacția Pozitivă și Histerezisul!

Conectăm o buclă de **reacție pozitivă** (rezistorul `R2` de la **ieșire** la **intrarea neinversoare `+`, pin `3`**, împreună cu `R1` spre masă).

> [!important] Diferența fundamentală față de Lab 04!
> - **Lab 04 (Reacție NEGATIVĂ $\to$ la pinul `-`)**: stabilizează ieșirea într-o zonă liniară ($v_- \approx v_+$).
> - **Lab 05 (Reacție POZITIVĂ $\to$ la pinul `+`)**: amplifică instantaneu orice început de basculare și **împinge violent ieșirea în saturație** ($U_{OH}$ sau $U_{OL}$)! Aici **NU mai există scurtcircuit virtual ($v_- \ne v_+$)**!

### Analogia termostatului de centrală (Intuiția Histerezisului!)
Imaginează-ți termostatul din casă setat în jurul a $21^\circ\text{C}$:
- Când temperatura **scade**, centrala pornește abia la **$20^\circ\text{C}$** (**pragul inferior $U_{PL}$**).
- Când temperatura **crește**, centrala nu se oprește la $20,1^\circ\text{C}$, ci merge până la **$22^\circ\text{C}$** (**pragul superior $U_{PH}$**)!
- Această „zonă tampon” dintre cele două praguri (**$20^\circ\text{C} \dots 22^\circ\text{C}$**) se numește **histerezis**! Ea împiedică centrala să pornească și să se oprească de 100 de ori pe minut din cauza curenților de aer (zgomotului)!

### Cum creează reacția pozitivă cele 2 praguri ($U_{PH}$ și $U_{PL}$)?
La comparatorul **inversor**, semnalul de intrare $u_i$ intră la pinul **`-` (inversor)**, iar la pinul **`+` (neinversor)** ajunge o fracțiune $\beta$ din propria ieșire (prin divizorul `R1`, `R2`):

$$\beta = \frac{R_1}{R_1 + R_2}, \qquad v_+ = \beta \cdot u_o$$

- **Cât timp ieșirea este SUS ($u_o = U_{OH} > 0$)**:
  - Pinul `+` stă la **pragul superior pozitiv**:
$$U_{PH} = \beta \cdot U_{OH} = \frac{R_1}{R_1 + R_2} \cdot U_{OH}$$
  - Când intrarea $u_i$ (la pinul `-`) **crește** și depășește $U_{PH}$, diferența $(v_+ - v_-)$ devine negativă $\Rightarrow$ ieșirea **basculează brusc în JOS**, la $U_{OL}$!
- **Odată ce ieșirea a căzut JOS ($u_o = U_{OL} < 0$)**:
  - Pinul `+` sare imediat la **pragul inferior negativ**:
$$U_{PL} = \beta \cdot U_{OL} = \frac{R_1}{R_1 + R_2} \cdot U_{OL}$$
  - Chiar dacă $u_i$ scade puțin sub $U_{PH}$ (sau are zgomot!), ieșirea **NU se întoarce**! Ea rămâne blocată jos la $U_{OL}$ până când $u_i$ **scade** complet sub $U_{PL}$ — abia atunci $(v_+ - v_-)$ redevine pozitiv și ieșirea **basculează brusc în SUS**, la $U_{OH}$!

### Lățimea ferestrei (buclei) de histerezis
$$\Delta U_H = U_{PH} - U_{PL} = \beta \cdot (U_{OH} - U_{OL})$$

```text
         u_o
          ^
   U_OH --+-------------o---------. (când u_i crește -> cade la U_PH!)
          |             ^         |
          |             |         v
   -------+-------------+----+----+-------> u_i
          |            U_PL  0   U_PH
          |             ^         |
          |             |         v
   U_OL --+-------------'---------o-------- (când u_i scade -> urcă la U_PL!)
                        |<-- ΔU_H -->|
```
*(Observă sensul **orar / în sensul acelor de ceasornic** al buclei — exact semnul unui comparator cu histerezis de tip **INVERSOR**!)*

---

## Cum spui la oral (răspunde direct la Cerința 4 din `Test_DEEA_Lab.pdf`!)
> „Un comparator cu histerezis folosește **reacție pozitivă** (de la ieșire la borna `+` prin divizorul `R1`–`R2`), ceea ce face circuitul să comute brusc între cele două niveluri de saturație ($U_{OH}$ și $U_{OL}$) la **două praguri diferite**: $U_{PH} = \beta U_{OH}$ la creșterea tensiunii de intrare și $U_{PL} = \beta U_{OL}$ la scăderea ei. Rolul histerezisului este să **elimine comutările false produse de zgomotul** suprapus peste semnalul de intrare și să asigure **fronturi de comutare rapide și curate** (între $U_{PL}$ și $U_{PH}$ ieșirea își memorează starea anterioară).”

---

## Legături utile
- Contrast cu reacția negativă: [[Reactia Negativa si Regulile AO Ideal]]
- Cum fixăm precis $U_{OH}$ și $U_{OL}$ (și implicit pragurile!): [[Dioda Zener si Limitatorul Bilateral Simetric]]
- Aplicat pe schema de laborator: [[Lab 05 - Comparator cu Histerezis Inversor (Schema si Componente)]]

---

## Autoverificare

> [!question]- De ce spunem că un comparator cu histerezis are „memorie” în interiorul ferestrei $(U_{PL}, U_{PH})$?
> Dacă tensiunea de intrare este, de exemplu, $u_i = 0\text{ V}$ (între $-2,4\text{ V}$ și $+2,4\text{ V}$), **nu poți ști** ce este la ieșire doar uitându-te la valoarea prezentă a lui $u_i$! Ieșirea este $U_{OH}$ dacă $u_i$ vine de jos (a crescut de la $-5\text{ V}$), sau $U_{OL}$ dacă $u_i$ vine de sus (a scăzut de la $+5\text{ V}$). Circuitul „ține minte” ultima stare!

> [!question]- Ce se întâmplă dacă semnalul sinusoidal aplicat la intrare are amplitudinea de doar $1\text{ V}$ (mai mică decât $U_{PH} = 2,4\text{ V}$)?
> Comparatorul **NU va bascula niciodată**! Tensiunea de intrare rămâne blocată în interiorul buclei de histerezis, deci ieșirea stă fixă pe una dintre saturații ($U_{OH}$ sau $U_{OL}$). De aceea în Lab 05 setăm `XFG1` la **$5\text{ V}$**!
