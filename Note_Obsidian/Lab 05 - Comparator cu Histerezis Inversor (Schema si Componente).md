---
tags:
  - lab05
  - multisim
  - examen
---

# Lab 05 — Comparator cu Histerezis Inversor (Schema și Componente)

← Înapoi la [[00_Cuprins_DEEA]]

Această notiță explică structura schemei compacte din `Lab.05_Comparator cu histerezis - inversor.pdf` (Fig. 1 și Fig. 9) și modul de conectare al instrumentelor cerut la **Subiectul 3** din `Test_DEEA_Lab.pdf`.

---

## 1. Scopul schemei
Circuitul este un **[[Comparatorul cu Histerezis si Reactia Pozitiva|comparator de tensiune cu histerezis de tip inversor]]** realizat cu [[Amplificatorul Operational (AO 741)|AO 741]] în **buclă de reacție pozitivă**. El convertește un semnal analogic de intrare (sinusoidal sau triunghiular) într-un **semnal dreptunghiular** cu comutare rapidă, imun la zgomot, având **două variante** de niveluri de ieșire (nefixate `CH_I_O` și fixate cu diode Zener `CH_I_F`).

---

## 2. Schema logică (Configurația Inversoare)

```text
                       R2 = 36 kΩ (REACȚIE POZITIVĂ -> la pinul +!)
                  +-----------------------/\/\/-----------------------+
                  |                                                   |
          R1=10kΩ |            |\                                     |
  GND o---/\/\/---+----------->| + (pin 3)          +---[ J3 ]--------+---o u_o (Ch B)
    (prin J1 jos)   nod 6      |   \                |   (Space)  nod 9    |
                               | AO \--- pin 6 -----+                     R4 = 10 kΩ
                               | 741/               |   R3=330Ω           (sarcină)
  u_i o----------------------->| - (pin 2)          +---/\/\/---+-> J3    |
  (XFG1 / Ch A)  (prin J2 sus) |/                              === D2    GND
                                                               /_\ (8V2)
                                                                |
                                                               \_/ D1
                                                               === (8V2)
                                                                |
                                                               GND
```

---

## 3. Ce face FIECARE componentă și DE CE este acolo?

| Componentă | Valoare / Tip | Rolul în circuit |
| :---: | :---: | :--- |
| **`U1`** | **`741`** *(SR = $0,5\text{ V}/\mu\text{s}$)* | [[Amplificatorul Operational (AO 741)\|AO]] folosit ca **comparator** (lucrează în regim de comutație/saturație, NU liniar!). Alimentat simetric cu **`V1 = +12 V`** (pin `7`, `VS+`) și **`V2 = -12 V`** (pin `4`, `VS-`). |
| **`R1`, `R2`** | **`10 kΩ`**, **`36 kΩ`** | **Divizorul de reacție pozitivă** spre pinul `3` (`+`)! Stabilește factorul de reacție: $$\beta = \frac{R_1}{R_1 + R_2} = \frac{10\text{ k}\Omega}{10\text{ k}\Omega + 36\text{ k}\Omega} = \frac{10}{46} \approx \mathbf{0,2174}$$ Acesta fixează pragurile de basculare $U_{PH} = \beta U_{OH}$ și $U_{PL} = \beta U_{OL}$. |
| **`R3`** | **`330 Ω`** | **Rezistor de limitare a curentului** pentru diodele Zener din limitatorul bilateral (`CH_I_F`) — preia diferența dintre saturația AO ($\pm 11,1\text{ V}$) și tensiunea Zener ($\pm 8,7\text{ V}$). |
| **`D1`, `D2`** | **`BZV55-B8V2`** | Două **diode Zener de $8,2\text{ V}$** în antiserie — formează **[[Dioda Zener si Limitatorul Bilateral Simetric\|limitatorul bilateral simetric]]** care fixează precis ieșirea la $\pm(8,2 + 0,65) \approx \pm 8,85\text{ V}$ (simulat $\pm 8,7\text{ V}$). |
| **`R4`** | **`10 kΩ`** | **[[Rezistorul si Rezistenta de Sarcina\|Rezistența de sarcină]]** conectată între ieșirea comparatorului (nod `9`) și masă (`0`). |
| **`J1` (`A`)** | Comutator SPDT | Pentru **inversor**: poziția **JOS** (leagă capătul lui `R1` la **masă / GND**!). *(În textul PDF apare uneori `K1, K2, K3` pentru `J1, J2, J3`.)* |
| **`J2` (`B`)** | Comutator SPDT | Pentru **inversor**: poziția **SUS** (duce semnalul de intrare direct la **pinul `2`, `-`**!). |
| **`J3` (`Space`)** | Comutator SPDT | Selectează varianta de ieșire: **STÂNGA (`CH_I_O`)** = direct din pinul `6` al AO (niveluri nefixate $\pm 11,1\text{ V}$); **DREAPTA (`CH_I_F`)** = după limitatorul Zener (niveluri fixate $\pm 8,7\text{ V}$)! |
| **`XFG1`** | **[[Generatorul de Functii (XFG1)\|Gen. Funcții]]** | Aplică la intrare (nod `16`, cu `COM` la GND) semnal **sinusoidal** (`5 V`, `100 Hz`) și apoi **triunghiular** (`5 V`, `100 Hz`, `Duty Cycle = 50%`). |
| **`XSC1`** | **[[Osciloscopul (XSC1)\|Osciloscop]]** | **Ch A (`+`)** la **intrare** (nod `16`), **Ch B (`+`)** la **ieșire** (nod `9`), bornele `-` la GND. Se folosește atât în modul **`Y/T`** (forme de undă), cât și în modul **`B/A`** (bucla de histerezis!). |

---

## 4. Conectarea instrumentelor la examen (`Test_DEEA_Lab.pdf` — Cerința 1)

1. **`XFG1` (Generator de funcții)**:
   - `COM` → la **masă (GND)**.
   - `+` → la **nodul de intrare** (nod `16`, conectat la `J2` și la `XSC1` Ch A `+`).
   - Amplitudinea trebuie să fie **$5\text{ V}$** (obligatoriu mai mare decât $U_{PH} = 2,4\text{ V}$, altfel comparatorul nu basculează!).
2. **`XSC1` (Osciloscop)**:
   - **Canalul A (`+`)** → la **intrare** (nod `16`), `-` la GND.
   - **Canalul B (`+`)** → la **ieșire** (nod `9`, adică **după `J3`**, astfel încât să măsoare ieșirea atât în varianta `CH_I_O`, cât și în `CH_I_F`!), `-` la GND.
3. **Notă pentru `DC Sweep Analysis` (Fig. 6 și Fig. 14 din PDF)**:
   - Pentru a ridica graficul precis al celor două ramuri ale caracteristicii de transfer, se înlocuiește temporar `XFG1` cu o sursă DC **`V3`** și se rulează `DC Sweep` în **două sensuri** (`-5 V → +5 V` și `+5 V → -5 V`).

---

## 5. Continuă studiul Lab 05
1. Analiza completă a celor două variante (`CH_I_O` și `CH_I_F`): [[Lab 05a - Comparator Nefixat vs Fixat (CH_I_O si CH_I_F)]]
2. Comparație și pregătire examen oral: [[Lab 05 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- Care este semnul vizual instant din schemă care îți spune că acesta e un **comparator cu histerezis** (Lab 05) și NU un amplificator liniar (Lab 04)?
> **Rezistorul de reacție (`R2 = 36 kΩ`) este legat la intrarea NEINVERSOARE (`+`, pin `3`)**, nu la intrarea inversoare (`-`)! Asta înseamnă **reacție pozitivă**!

> [!question]- De ce am pus Canalul B al osciloscopului și rezistorul de reacție `R2` **după** comutatorul `J3` (în nodul `9`)?
> Pentru ca atunci când comutăm `J3` pe limitatorul Zener (`CH_I_F`), **reacția pozitivă `R2` să ia tensiunea limitată ($\pm 8,7\text{ V}$)**, nu tensiunea brută de la pinul `6` ($\pm 11,1\text{ V}$)! Astfel, limitatorul fixează atât nivelurile de ieșire, cât și pragurile de basculare!
