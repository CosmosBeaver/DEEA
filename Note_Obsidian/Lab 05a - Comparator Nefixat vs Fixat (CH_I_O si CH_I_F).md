---
tags:
  - lab05
  - ao
  - variante
---

# Lab 05a — Comparator Nefixat (`CH_I_O`) vs. Fixat (`CH_I_F`)

← Înapoi la [[Lab 05 - Comparator cu Histerezis Inversor (Schema si Componente)]] | [[00_Cuprins_DEEA]]

În ambele variante (`J1` jos, `J2` sus), aplicăm la intrare pe rând de la [[Generatorul de Functii (XFG1)|`XFG1`]]:
1. **Semnal sinusoidal**: amplitudine **`5 V`**, frecvență **`100 Hz`** ($T = 10\text{ ms}$).
2. **Semnal triunghiular**: amplitudine **`5 V`**, frecvență **`100 Hz`**, **factor de umplere (`Duty Cycle`) `50%`**.

Setări [[Osciloscopul (XSC1)|osciloscop `XSC1`]]: `Timebase = 2 ms/Div` (1 perioadă = $10\text{ ms}$ = 5 diviziuni), `Ch A = 2 V/Div` sau `5 V/Div`, `Ch B = 5 V/Div`, cuplaj **`DC`**.

---

## 1. Cum citim formele de undă în timp (`Y/T`)?

Indiferent dacă intrarea (Ch A) este **sinusoidală** sau **triunghiulară**, ieșirea (Ch B) este un **semnal DREPTUNGHIULAR** de aceeași frecvență ($100\text{ Hz}$), **inversat și ușor întârziat ca moment de comutare** (pentru că basculează abia la pragurile $\pm U_P$, NU la trecerea prin $0\text{ V}$!):

```text
  Intrare (Ch A, triunghi/sinus ±5V):
   +5V |     /\              /\
  +U_PH|..../..\............/..\....  <- Când u_i URCA și atinge +U_PH:
    0V |---/----\----------/----\---     ieșirea CADE brusc de la U_OH la U_OL!
  -U_PL|../......\......../......\..  <- Când u_i COBOARĂ și atinge -U_PL:
   -5V | /        \      /        \      ieșirea URCĂ brusc de la U_OL la U_OH!
                   \/

  Ieșire (Ch B, dreptunghiulară):
  +U_OH|----+     +------+     +----
       |    |     |      |     |
    0V |----|-----|------|-----|----
       |    |     |      |     |
  -U_OL|    +-----+      +-----+
            ^     ^
         u_i=+U_PH  u_i=-U_PL  (pui cursorul 1 și 2 exact pe fronturile verticale!)
```

> [!tip] Trucul cu cursoarele în modul `Y/T` (exact ca în Fig. 2, 4, 10, 12 din PDF!)
> - Pui **cursorul 1** exact pe **frontul descrescător** al ieșirii (unde Ch B cade brusc din $+U_{OH}$ în $-U_{OL}$) $\Rightarrow$ citești **`VA1`**, care este chiar **$+U_{PH}$**!
> - Pui **cursorul 2** exact pe **frontul crescător** al ieșirii (unde Ch B urcă brusc din $-U_{OL}$ în $+U_{OH}$) $\Rightarrow$ citești **`VA2`**, care este chiar **$-U_{PL}$**!
> - **De ce testăm și cu semnal triunghiular?** Pentru că semnalul triunghiular variază **liniar** în timp (pantă constantă), ceea ce face și mai ușor de văzut și măsurat cu precizie momentul exact al pragurilor de basculare!

---

## 2. Vizualizarea Buclei de Histerezis (`B/A` și `DC Sweep`)

1. **Pe osciloscop — butonul `B/A`** (Fig. 3, 5, 11, 13):
   - Afișează direct **bucla dreptunghiulară completă** $u_o = f(u_i)$ (ambele sensuri suprapuse!).
   - *Observație*: forma buclei în `B/A` este **identică** fie că aplici sinusoidă, fie triunghi la intrare (pentru că depinde doar de valorile $u_i$, nu de forma lui în timp!).
2. **Prin `DC Sweep Analysis` (cu sursa DC `V3`)** (Fig. 7–8 și Fig. 15–16):
   - O analiză DC Sweep merge într-un singur sens odată, deci **se rulează de două ori**:
     - **Baleiaj crescător (`-5 V` $\to$ `+5 V`, pas pozitiv)**: obții doar ramura superioară care cade brusc la **$U_{PH}$** ($+2,4\text{ V}$ la `CH_I_O`, $+1,9\text{ V}$ la `CH_I_F`).
     - **Baleiaj descrescător (`+5 V` $\to$ `-5 V`, pas negativ)**: obții doar ramura inferioară care urcă brusc la **$U_{PL}$** ($-2,4\text{ V}$ la `CH_I_O`, $-1,9\text{ V}$ la `CH_I_F`).

---

## 3. Varianta a) `CH_I_O` — Niveluri NEFIXATE (`J3` la stânga, direct din AO `741`)

- Ieșirea oscilează între nivelurile de saturație ale AO `741` ($\approx V_{CC} - 1\text{ V}$).
- Factorul de reacție pozitivă: $\beta = \frac{R_1}{R_1 + R_2} = \frac{10}{10 + 36} = \frac{10}{46} \approx 0,2174$.

| Mărime | Simulare (`XSC1` & `DC Sweep`) | Teorie (Predicție) |
| :--- | :---: | :---: |
| Nivel înalt **$U_{OH}$** | **$+11,1\text{ V}$** | $V_1 - 1\text{ V} = 12 - 1 = \mathbf{+11\text{ V}}$ |
| Nivel scăzut **$U_{OL}$** | **$-11,1\text{ V}$** | $-V_2 + 1\text{ V} = -12 + 1 = \mathbf{-11\text{ V}}$ |
| Prag superior **$U_{PH}$** *(comutare $U_{OH} \to U_{OL}$)* | **$+2,4\text{ V}$** | $\beta \cdot U_{OH} = \frac{10}{46} \cdot 11 = \mathbf{+2,39\text{ V}}$ |
| Prag inferior **$U_{PL}$** *(comutare $U_{OL} \to U_{OH}$)* | **$-2,4\text{ V}$** | $\beta \cdot U_{OL} = \frac{10}{46} \cdot (-11) = \mathbf{-2,39\text{ V}}$ |
| Lățime histerezis **$\Delta U_H = U_{PH} - U_{PL}$** | **$4,8\text{ V}$** | **$4,78\text{ V}$** |

---

## 4. Varianta b) `CH_I_F` — Niveluri FIXATE (`J3` la dreapta, cu diode Zener `BZV55-B8V2`)

- Ieșirea trece prin [[Dioda Zener si Limitatorul Bilateral Simetric|limitatorul bilateral simetric]] (`R3 = 330 Ω`, `D1`, `D2` cu $U_{ZT} = 8,2\text{ V}$, $U_D \approx 0,65\text{ V}$).
- Deoarece nivelurile de ieșire scad de la $\pm 11,1\text{ V}$ la $\pm 8,7\text{ V}$, și **pragurile de comutare** $U_P = \beta \cdot U_O$ **scad proporțional**!

| Mărime | Simulare (`XSC1` & `DC Sweep`) | Teorie (Predicție) |
| :--- | :---: | :---: |
| Nivel înalt **$U_{OH}$** | **$+8,7\text{ V}$** | $+(U_{ZT} + U_D) = 8,2 + 0,65 = \mathbf{+8,85\text{ V}}$ |
| Nivel scăzut **$U_{OL}$** | **$-8,7\text{ V}$** | $-(U_{ZT} + U_D) = -(8,2 + 0,65) = \mathbf{-8,85\text{ V}}$ |
| Prag superior **$U_{PH}$** *(comutare $U_{OH} \to U_{OL}$)* | **$+1,9\text{ V}$** | $\beta \cdot U_{OH} = \frac{10}{46} \cdot 8,85 = \mathbf{+1,92\text{ V}}$ |
| Prag inferior **$U_{PL}$** *(comutare $U_{OL} \to U_{OH}$)* | **$-1,9\text{ V}$** | $\beta \cdot U_{OL} = \frac{10}{46} \cdot (-8,85) = \mathbf{-1,92\text{ V}}$ |
| Lățime histerezis **$\Delta U_H = U_{PH} - U_{PL}$** | **$3,8\text{ V}$** | **$3,84\text{ V}$** |

---

## Cum spui la oral
> „Când aplicăm de la `XFG1` un semnal sinusoidal și apoi triunghiular de $5\text{ V}$ și $100\text{ Hz}$, pe osciloscop (Ch B) obținem un **semnal dreptunghiular** de aceeași frecvență, inversat față de intrare: când intrarea crește și atinge pragul superior $U_{PH}$, ieșirea basculează brusc din $U_{OH}$ în $U_{OL}$; când intrarea scade și atinge pragul inferior $U_{PL}$, ieșirea revine brusc la $U_{OH}$. În varianta fără limitator (`CH_I_O`), nivelurile sunt $\pm 11,1\text{ V}$ și pragurile $\pm 2,4\text{ V}$. Comutând `J3` pe limitatorul cu diode Zener (`CH_I_F`), fixăm stabil nivelurile la $\pm 8,7\text{ V}$, iar pragurile se îngustează proporțional la $\pm 1,9\text{ V}$.”

---

## Pasul final pentru Lab 05
→ [[Lab 05 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- Cum poți verifica imediat pe ecranul osciloscopului (`Y/T`) dacă comparatorul este **inversor** (și nu neinversor)?
> Când intrarea (Ch A) **urcă** peste pragul pozitiv $+U_{PH}$, ieșirea (Ch B) **CADE** de la $+U_{OH}$ la $-U_{OL}$ (merge în sens invers intrării)! La un comparator neinversor ar urca.

> [!question]- De ce trebuie rulate DOUĂ analize `DC Sweep` separate (`-5V → +5V` și `+5V → -5V`) pentru a vedea întreaga buclă de histerezis?
> Pentru că în interiorul buclei $(U_{PL}, U_{PH})$, ieșirea depinde de **sensul de variație** al intrării! Baleiajul crescător surprinde doar pragul de cădere $U_{PH}$, iar cel descrescător surprinde doar pragul de urcare $U_{PL}$.
