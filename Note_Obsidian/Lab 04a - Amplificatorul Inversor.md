---
tags:
  - lab04
  - ao
  - variante
---

# Lab 04a — Amplificatorul Inversor (`AO_I`)

← Înapoi la [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]] | [[00_Cuprins_DEEA]]

## 1. Configurația în schema ta (`Schema_Lab04.png`)
Exact poziția din screenshot (cu **`XFG1 (+)` conectat la nodul `9`** în locul lui `V1`!):
- **`S1` = SUS**: semnalul de intrare $u_i$ ajunge prin **`R5 = 10 kΩ`** la intrarea **inversoare (`-`, pin `2`)**.
- **`S2` = JOS**: intrarea **neinversoare (`+`, pin `3`)** este conectată prin **`R1 = 6,8 kΩ`** la **masă (GND)**.
- **`R4 = 20 kΩ`**: închide bucla de [[Reactia Negativa si Regulile AO Ideal|reacție negativă]] de la ieșire (pin `6`) la pinul `2` (`-`).

```text
                      R4 = 20 kΩ (reacție negativă)
                   +---------/\/\/---------+
                   |                       |
          R5=10kΩ  |       |\              |
  u_i o---/\/\/----+------>| - (pin 2)     |
   (Ch A)       nod 2      |   \           +-----o u_o (Ch B)
                (masă      | AO \----------+     |
                virtuală)  | 741/                R3 = 5,6 kΩ (sarcină)
  GND o---/\/\/----------->| + (pin 3)           |
          R1=6.8kΩ         |/                   GND
```

---

## 2. De ce amplificarea este $A_{UR0} = -2$? (Deducere în 3 rânduri!)

Folosim cele **2 reguli de aur** din [[Reactia Negativa si Regulile AO Ideal]]:
1. Deoarece pinul `3` (`+`) e legat la masă prin `R1` și nu trece curent în pinul `3` ($I_+ = 0$), avem $v_+ = 0\text{ V}$. Prin **scurtcircuitul virtual**, și nodul `2` stă la **$v_- \approx v_+ = 0\text{ V}$** (**masă virtuală**!).
2. Curentul de intrare prin `R5` este $I_{R5} = \frac{u_i - 0}{R_5} = \frac{u_i}{R_5}$.
3. Deoarece în pinul `2` nu intră curent ($I_- = 0$), **același curent** trece prin `R4` spre ieșire: $I_{R4} = \frac{0 - u_o}{R_4} = -\frac{u_o}{R_4}$. Egalându-i:

$$\frac{u_i}{R_5} = -\frac{u_o}{R_4} \quad \Longrightarrow \quad \mathbf{A_{UR0} = \frac{u_o}{u_i} = -\frac{R_4}{R_5} = -\frac{20\text{ k}\Omega}{10\text{ k}\Omega} = -2}$$

- **Semnul minus (`-`)** înseamnă **inversare de fază (defazaj $180^\circ$)**!
- **Valoarea `2`** înseamnă că amplitudinea semnalului de ieșire este **dublă** față de cea de intrare!

---

## 3. Ce vezi pe [[Osciloscopul (XSC1)|osciloscop]] (`XFG1`: sinusoidal, $U_{im} = 10\text{ mV}$, $f = 1\text{ kHz}$)

- **Setări recomandate**: `Timebase = 200 μs/Div` (1 perioadă = $1\text{ ms}$ = 5 pătrățele), **Ch A (Intrare)** = `5 mV/Div`, **Ch B (Ieșire)** = `10 mV/Div`, cuplaj `DC`.
- **Forma de undă**: două sinusoide de aceeași frecvență ($1\text{ kHz}$), aflate **în opoziție de fază ($180^\circ$)** — când intrarea (Ch A) e la maximul pozitiv ($+10\text{ mV}$), ieșirea (Ch B) e simultan la minimul negativ ($-20\text{ mV}$)!

```text
  Intrare (Ch A, 10 mV):     /\        /\
                         ---/  \      /  \---
                                \    /
                                 \  /
                                  \/
  Ieșire (Ch B, 20 mV):          /\        /\     <- Opoziție de fază (180°)
                         ---\   /  \      /       <- Amplitudine DUBLĂ (2x)!
                             \ /    \    /
                              V      \  /
                                      \/
```

> [!tip] Nu te păcăli la ecran!
> Dacă Ch A este pe `5 mV/Div` și Ch B pe `10 mV/Div` (ca în Fig. 6 din PDF), ambele sinusoide ocupă **2 diviziuni** pe verticală (par la fel de mari!), dar $2 \times 5\text{ mV} = \mathbf{10\text{ mV}}$ la intrare vs $2 \times 10\text{ mV} = \mathbf{20\text{ mV}}$ la ieșire! Dacă pui ambele canale pe `10 mV/Div`, vei vedea direct ieșirea de 2 ori mai mare decât intrarea.

---

## 4. Rezultate numerice (Simulare vs Teorie din Lab 04)

| Mărime                                                         |                             Simulare (Multisim)                             |                 Teorie (Predicție)                  |         |                                    |
| :------------------------------------------------------------- | :-------------------------------------------------------------------------: | :-------------------------------------------------: | ------- | ---------------------------------- |
| Amplificarea în buclă închisă **$A_{UR0}$**                    | **$-2$** ($U_{om}/U_{im} = 20\text{ mV}/10\text{ mV}$, defazaj $180^\circ$) |              $-R_4/R_5 = \mathbf{-2}$               |         |                                    |
| Câștigul în decibeli **$G_{UR0}$**                             |                            **$6,02\text{ dB}$**                             |                      $20\log$                       | -2      | = 6,02\text{ dB}$                  |
| Banda de trecere **$f_{sr}$** (AC Analysis)                    |             **$316\text{ kHz}$** *(pantă $-20\text{ dB/dec}$)*              |                       $f_t /$                       | A_{UR0} | = 1\text{ MHz}/2 = 500\text{ kHz}$ |
| Niveluri de saturație **$U_{Osat}$** (DC Sweep)                |                          **$\pm 11,12\text{ V}$**                           | $\approx \pm 11,5\text{ V}$ (sub $\pm 12\text{ V}$) |         |                                    |
| Domeniu liniar maxim la intrare **$U_{im,max}$**               |          **$\pm 5\text{ V}$** (pentru $U_{om,max} = 10\text{ V}$)           |         $10\text{ V} / 2 = \pm 5\text{ V}$          |         |                                    |
| Tensiune de offset la ieșire **$U_{O,OS}$** (cu `R1 = 6,8 kΩ`) |       **$\approx 3,39\text{ mV}$** *(scăzut de la $4,54\text{ mV}$)*        |     $\le 15\text{ mV}$ (valoare tipică maximă)      |         |                                    |

---

## Cum spui la oral
> „În configurația inversoare (`S1` sus, `S2` jos), semnalul de intrare se aplică prin `R5 = 10 kΩ` la intrarea inversoare (`-`), iar intrarea neinversoare (`+`) este legată la masă prin rezistorul de compensare a offsetului `R1 = 6,8 kΩ`. Datorită reacției negative prin `R4 = 20 kΩ`, nodul `2` devine o masă virtuală și amplificarea este $A_{UR0} = -R_4/R_5 = -2$. Pe osciloscop vedem că semnalul de ieșire (Ch B) are amplitudine dublă față de intrare ($20\text{ mV}$ față de $10\text{ mV}$) și este **defazat cu $180^\circ$** (inversat).”

---

## Continuă cu configurația Neinversoare
→ [[Lab 04b - Amplificatorul Neinversor]]

---

## Autoverificare

> [!question]- Ce potențial are nodul `2` (pinul `-` al lui `741`) atunci când amplificatorul inversor funcționează liniar (nesaturat)?
> Aproximativ **$0\text{ V}$** (**masă virtuală**!), deoarece reacția negativă forțează $v_- \approx v_+$, iar pinul `+` este legat la masă prin `R1`.

> [!question]- Cum ai putea mări amplificarea inversorului de la `-2` la `-5` schimbând un singur rezistor din schema ta?
> Fie mărești rezistorul de reacție **`R4`** de la $20\text{ k}\Omega$ la **$50\text{ k}\Omega$** ($-50/10 = -5$), fie micșorezi **`R5`** de la $10\text{ k}\Omega$ la **$4\text{ k}\Omega$** ($-20/4 = -5$).
