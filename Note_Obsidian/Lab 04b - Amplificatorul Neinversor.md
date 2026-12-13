---
tags:
  - lab04
  - ao
  - variante
---

# Lab 04b — Amplificatorul Neinversor (`AO_N`)

← Înapoi la [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]] | [[00_Cuprins_DEEA]]

## 1. Configurația în schema ta (`Schema_Lab04.png`)
Apeși o dată tasta **`Space`** (ambele comutatoare `S1` și `S2` basculează împreună, cu `XFG1 (+)` la nodul `9`):
- **`S2` = SUS**: semnalul de intrare $u_i$ intră prin **`R2 = 6,8 kΩ`** direct în intrarea **neinversoare (`+`, pin `3`)**.
- **`S1` = JOS**: rezistorul **`R5 = 10 kΩ`** este conectat la **masă (GND)**!
- **`R4 = 20 kΩ`**: rămâne tot în bucla de [[Reactia Negativa si Regulile AO Ideal|reacție negativă]] de la ieșire (pin `6`) la pinul `2` (`-`), formând împreună cu `R5` un **divizor de tensiune**!

```text
                      R4 = 20 kΩ (reacție negativă)
                   +---------/\/\/---------+
                   |                       |
          R5=10kΩ  |       |\              |
  GND o---/\/\/----+------>| - (pin 2)     |
               nod 2       |   \           +-----o u_o (Ch B)
               (v- ≈ u_i)  | AO \----------+     |
                           | 741/                R3 = 5,6 kΩ (sarcină)
  u_i o---/\/\/----------->| + (pin 3)           |
  (Ch A)  R2=6.8kΩ         |/                   GND
```

---

## 2. De ce amplificarea este $A_{UR0} = +3$? (Deducere în 3 rânduri!)

Folosim din nou cele **2 reguli de aur** din [[Reactia Negativa si Regulile AO Ideal]]:
1. Deoarece nu intră curent în pinul `3` (`+`, $I_+ = 0$), pe rezistorul `R2 = 6,8 kΩ` nu cade tensiune de semnal $\Rightarrow v_+ = u_i$. Prin **scurtcircuitul virtual**, și pinul `2` (`-`) are potențialul **$v_- \approx v_+ = u_i$**.
2. Deoarece nu intră curent nici în pinul `2` (`-`, $I_- = 0$), rezistoarele `R4` și `R5` formează un simplu **divizor de tensiune** de la ieșirea $u_o$ spre masă:
$$v_- = u_o \cdot \frac{R_5}{R_5 + R_4}$$
3. Punem $v_- = u_i$ și scoatem raportul $u_o / u_i$:

$$u_i = u_o \cdot \frac{R_5}{R_5 + R_4} \quad \Longrightarrow \quad \mathbf{A_{UR0} = \frac{u_o}{u_i} = 1 + \frac{R_4}{R_5} = 1 + \frac{20\text{ k}\Omega}{10\text{ k}\Omega} = +3}$$

- **Semnul plus (`+`)** înseamnă **sinfazat (defazaj $0^\circ$)** — ieșirea urmărește exact faza intrării!
- **Valoarea `3`** (mereu $\ge 1$, mai mare cu 1 decât modulul inversorului pentru aceleași rezistoare!): amplitudinea de la ieșire este **triplă** față de intrare!

---

## 3. Ce vezi pe [[Osciloscopul (XSC1)|osciloscop]] (`XFG1`: sinusoidal, $U_{im} = 10\text{ mV}$, $f = 1\text{ kHz}$)

- **Setări recomandate**: `Timebase = 200 μs/Div`, **Ch A (Intrare)** = `5 mV/Div`, **Ch B (Ieșire)** = `20 mV/Div` (sau `10 mV/Div`), cuplaj `DC`.
- **Forma de undă**: două sinusoide **în fază (sinfazate, defazaj $0^\circ$)** — când intrarea (Ch A) atinge maximul $+10\text{ mV}$, ieșirea (Ch B) atinge simultan maximul **$+30\text{ mV}$**!

```text
  Ieșire (Ch B, 30 mV):      /\            /\      <- Amplitudine TRIPLĂ (3x)!
                            /  \          /  \
  Intrare (Ch A, 10 mV):   / /\ \        / /\ \    <- În FAZĂ (0° / sinfazat)!
                         -/ /  \ \      / /  \ \-
                            \  /  \    /  \  /
                             \/    \  /    \/
                                    \/
```

---

## 4. Rezultate numerice (Simulare vs Teorie din Lab 04)

| Mărime                                                         |                            Simulare (Multisim)                            |                     Teorie (Predicție)                     |
| :------------------------------------------------------------- | :-----------------------------------------------------------------------: | :--------------------------------------------------------: |
| Amplificarea în buclă închisă **$A_{UR0}$**                    | **$+3$** ($U_{om}/U_{im} = 30\text{ mV}/10\text{ mV}$, defazaj $0^\circ$) |                $1 + R_4/R_5 = \mathbf{+3}$                 |
| Câștigul în decibeli **$G_{UR0}$**                             |                           **$9,54\text{ dB}$**                            |                $20\log 3 = 9,54\text{ dB}$                 |
| Banda de trecere **$f_{sr}$** (AC Analysis)                    |            **$330\text{ kHz}$** *(pantă $-20\text{ dB/dec}$)*             | $f_t / A_{UR0} = 1\text{ MHz}/3 = \mathbf{333\text{ kHz}}$ |
| Niveluri de saturație **$U_{Osat}$** (DC Sweep)                |                 **$\pm 11,12\text{ V}$** *(neschimbate!)*                 |                $\approx \pm 11,5\text{ V}$                 |
| Domeniu liniar maxim la intrare **$U_{im,max}$**               |        **$\pm 3,29\text{ V}$** (pentru $U_{om,max} = 10\text{ V}$)        |           $10\text{ V} / 3 = \pm 3,33\text{ V}$            |
| Tensiune de offset la ieșire **$U_{O,OS}$** (cu `R2 = 6,8 kΩ`) |                       **$\approx 3,39\text{ mV}$**                        |                     $\le 15\text{ mV}$                     |

> [!important] Observă un avantaj ascuns al Neinversorului!
> - **Rezistența de intrare** a amplificatorului neinversor este **foarte mare** (teoretic infinită, deoarece semnalul intră direct în pinul `+` al AO), pe când la [[Lab 04a - Amplificatorul Inversor|inversor]] rezistența de intrare este limitată la doar $R_5 = 10\text{ k}\Omega$!
> - În schimb, **domeniul liniar de intrare** este mai îngust ($\pm 3,3\text{ V}$ față de $\pm 5\text{ V}$) tocmai pentru că amplificarea e mai mare (`3` față de `2`), deci atinge saturația de $\pm 11,1\text{ V}$ mai repede!

---

## Cum spui la oral
> „Apăsând `Space`, `S1` leagă `R5 = 10 kΩ` la masă, iar `S2` aplică semnalul de intrare prin rezistorul de compensare `R2 = 6,8 kΩ` la intrarea neinversoare (`+`). Reacția rămâne negativă (prin divizorul `R4`–`R5` la pinul `-`), iar amplificarea devine $A_{UR0} = 1 + R_4/R_5 = +3$. Pe osciloscop observăm că semnalul de ieșire (Ch B) este **în fază (sinfazat, $0^\circ$)** cu intrarea și are amplitudine de **3 ori mai mare** ($30\text{ mV}$ față de $10\text{ mV}$).”

---

## Pasul final pentru examenul oral
→ [[Lab 04 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- De ce la amplificatorul neinversor **NU** există „masă virtuală” la pinul `2` (`-`)?
> Pentru că pinul `3` (`+`) nu mai e la masă ($0\text{ V}$), ci primește semnalul $u_i$! Deci prin scurtcircuitul virtual, pinul `2` (`-`) are potențialul **$v_- \approx u_i$** (urmărește semnalul de intrare, nu zero!).

> [!question]- Ce rol are rezistorul `R2 = 6,8 kΩ` pus în serie cu intrarea neinversoare? Ne scade el amplificarea?
> **Nu scade deloc amplificarea**, deoarece curentul de semnal care intră în pinul `+` este practic zero ($I_+ = 0$)! Singurul lui rol este **compensarea curenților de polarizare DC ($I_B$)**, egalizând rezistența văzută de pinul `+` ($6,8\text{ k}\Omega$) cu cea văzută de pinul `-` ($R_5 \parallel R_4 = 6,67\text{ k}\Omega$), pentru a reduce tensiunea de offset la ieșire!
