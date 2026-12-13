---
tags:
  - examen
  - sinteza
  - deea
---

# Ghid Rapid de Examen Oral — DEEA (Toate cele 3 Laboratoare)

← Înapoi la [[00_Cuprins_DEEA]]

> [!tip] Folosește această pagină cu **5 minute înainte să intri la examen**!
> Aici ai **harta completă** pentru oricare dintre cele 3 subiecte extrase aleatoriu din `Test_DEEA_Lab.pdf`.

---

## Tabel Comparativ Rapid: Cele 3 Subiecte de Examen

| Aspect                      | Subiectul 1: Lab 03 (Redresor)                                                                                                                   | Subiectul 2: Lab 04 (Amplificator AO)                                                                                                | Subiectul 3: Lab 05 (Comparator AO)                                                                                           |
| :-------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Circuitul**               | [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)\|Redresor bialternanță în punte]]                                                       | [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)\|Amplificator inversor & neinversor]]                                | [[Lab 05 - Comparator cu Histerezis Inversor (Schema si Componente)\|Comparator cu histerezis - inversor]]                    |
| **Element activ**           | Punte **`PM 1B4B42`** (4 diode)                                                                                                                  | **`AO 741`** ($\pm 12\text{ V}$)                                                                                                     | **`AO 741`** ($\pm 12\text{ V}$) + Zener `BZV55-B8V2`                                                                         |
| **Tip reacție / Regim**     | Fără reacție (redresare AC $\to$ DC)                                                                                                             | **Reacție NEGATIVĂ** (pin `-`, **liniar**)                                                                                           | **Reacție POZITIVĂ** (pin `+`, **comutație**)                                                                                 |
| **Sursă de intrare**        | `V1` AC: **$16,97\text{ V}$ vârf** ($12\text{ V}$ ef.), **$50\text{ Hz}$**                                                                       | **`XFG1`**: Sinus, **$10\text{ mV}$**, **$1\text{ kHz}$** *(scoți `V1`!)*                                                            | **`XFG1`**: Sinus & Triunghi (`50%`), **$5\text{ V}$**, **$100\text{ Hz}$**                                                   |
| **Instrumente**             | `XSC1` (**1 canal: Ch A** pe ieșire) + `XMM1` (DC & AC)                                                                                          | `XSC1` (**Ch A = intrare**, **Ch B = ieșire**) + `XMM1`                                                                              | `XSC1` (**Ch A = intrare**, **Ch B = ieșire**) în **`Y/T`** și **`B/A`**                                                      |
| **Formă de undă ieșire**    | Arce $100\text{ Hz}$ $\to$ Dinți fierăstrău $\to$ Linie dreaptă                                                                                  | Sinusoidă amplificată ($2\times$ inversată / $3\times$ în fază)                                                                      | **Dreptunghiulară** $100\text{ Hz}$ (inversată, cu histerezis)                                                                |
| **Formule de aur**          | $U_O = \frac{2U_{sm}}{\pi}$, $r = \frac{U_{oef\sim}}{U_O} = \frac{1}{4\sqrt{3}fCR_L}$                                                            | Inv: $A = -\frac{R_4}{R_5} = -2$<br>Neinv: $A = 1 + \frac{R_4}{R_5} = +3$                                                            | $\beta = \frac{R_1}{R_1+R_2} = \frac{10}{46}$<br>$U_{PH} = \beta U_{OH}$, $U_{PL} = \beta U_{OL}$                             |
| **Valori cheie (Simulare)** | Gol: $U_O=10,65\text{ V}, r=0,49$<br>`C1_R2`: $14,94\text{ V}, r=0,024$<br>`C2_R1`: $15,69\text{ V}, r=0,00025$                                  | Inv: $20\text{ mV}$ ($180^\circ$), $U_{Osat}=\pm 11,1\text{ V}$<br>Neinv: $30\text{ mV}$ ($0^\circ$), $f_{sr}\approx 330\text{ kHz}$ | `CH_I_O`: $\pm 11,1\text{ V}$, praguri **$\pm 2,4\text{ V}$**<br>`CH_I_F`: $\pm 8,7\text{ V}$, praguri **$\pm 1,9\text{ V}$** |
| **CAPCANA #1 în Multisim!** | **NU lega sursa `V1` la GND!** (scurtcircuitezi o diodă din punte!). Pe `C2_R1` treci `XSC1` pe **`AC`** ca să vezi ondulația de $14\text{ mV}$! | **Deconectează `V1 = 12V`** și leagă `XFG1 (+)` la nodul `9`! Apoi apasă **`Space`** ca să comuți simultan `S1` & `S2`!              | Amplitudinea `XFG1` trebuie să fie **$5\text{ V} > U_{PH}$**! `XSC1` Ch B și `R2` trebuie legate **după `J3`** (nod `9`)!     |

---

## Cele 3 Fraze „Ancoră” (dacă emoțiile te blochează la început!)

1. **Dacă pici pe Lab 03 ([[Lab 03 - Comparatie si Pregatire Examen Oral\|Detalii]])**:
   > *„Puntea `1B4B42` redresează ambele semialternanțe dublând frecvența la $100\text{ Hz}$, iar condensatorul în paralel netezește ondulațiile — cu cât constanta de timp $R_L \cdot C$ e mai mare, cu atât $U_O$ crește spre vârf și factorul de ondulație $r$ scade spre zero.”*

2. **Dacă pici pe Lab 04 ([[Lab 04 - Comparatie si Pregatire Examen Oral\|Detalii]])**:
   > *„AO `741` alimentat la $\pm 12\text{ V}$ lucrează cu **reacție negativă** prin `R4 = 20 kΩ`: ca inversor (`S1` sus, `S2` jos) amplifică cu $-R_4/R_5 = -2$ (defazaj $180^\circ$), iar apăsând `Space` ca neinversor amplifică cu $1 + R_4/R_5 = +3$ (sinfazat $0^\circ$), cu `R1/R2 = 6,8 kΩ` pentru compensarea offsetului.”*

3. **Dacă pici pe Lab 05 ([[Lab 05 - Comparatie si Pregatire Examen Oral\|Detalii]])**:
   > *„AO `741` închis în **reacție pozitivă** prin `R1/R2` transformă semnalul sinusoidal sau triunghiular într-un semnal dreptunghiular, basculând la două praguri diferite ($U_{PH}, U_{PL} = \beta U_O$) — histerezisul elimină comutările false din zgomot, iar diodele Zener `BZV55-B8V2` fixează stabil nivelurile la $\pm 8,7\text{ V}$ și pragurile la $\pm 1,9\text{ V}$.”*

---

## Linkuri rapide către fișele complete de examen
- [[Lab 03 - Comparatie si Pregatire Examen Oral]]
- [[Lab 04 - Comparatie si Pregatire Examen Oral]]
- [[Lab 05 - Comparatie si Pregatire Examen Oral]]
