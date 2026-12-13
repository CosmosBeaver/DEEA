---
tags:
  - lab04
  - multisim
  - examen
---

# Lab 04 — Amplificatoare cu AO (Schema Ta și Rolul Componentelor)

← Înapoi la [[00_Cuprins_DEEA]]

## Scopul schemei tale de laborator
Această schemă compactă realizează **ambele configurații fundamentale de amplificatoare de c.c. în buclă închisă** cu [[Amplificatorul Operational (AO 741)|AO 741]] — **Amplificator Inversor** și **Amplificator Neinversor** — permițând comutarea instantanee între ele cu o singură tastă (**`Space`**)!

![[Schema_Lab04.png]]

---

## 1. Ce face FIECARE componentă din schema ta și DE CE este acolo?

| Componentă (Schema ta) |   Valoare / Tip    | Ce face și DE CE este acolo                                                                                                                                                                                                                                                                             |                                    Echivalent în PDF (`Lab.04`)                                     |               |
| :--------------------: | :----------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------: | ------------- |
|        **`U1`**        |     **`741`**      | Elementul activ ([[Amplificatorul Operational (AO 741)]])                                                                                                                                                                                                                                               |      AO]]): amplifică diferența $(v_+ - v_-)$ și furnizează semnalul amplificat la pinul `6`.       | `U1 (741)`    |
|        **`V2`**        |   **`12 V` DC**    | **Alimentarea negativă (`-12 V`)** la pinul `4` (`V-`, sus): borna `+` e la masă, deci pinul `4` primește `-12 V`.                                                                                                                                                                                      |                                             `V1 (12V)`                                              |               |
|        **`V3`**        |   **`12 V` DC**    | **Alimentarea pozitivă (`+12 V`)** la pinul `7` (`V+`, jos): borna `-` e la masă, deci pinul `7` primește `+12 V`.                                                                                                                                                                                      |                                             `V2 (12V)`                                              |               |
|        **`R4`**        |    **`20 kΩ`**     | **Rezistorul de reacție negativă** (*feedback*): leagă ieșirea (pin `6`) la intrarea inversoare (pin `2`). Împreună cu `R5` fixează câștigul stabil al circuitului ([[Reactia Negativa si Regulile AO Ideal]]).                                                                                         |                                            `R2 (20 kΩ)`                                             |               |
|        **`R5`**        |    **`10 kΩ`**     | **Rezistorul de pe ramura inversoare**: între `S1` și pinul `2`. La inversor primește semnalul; la neinversor merge la masă și formează cu `R4` divizorul de reacție!                                                                                                                                   |                                            `R1 (10 kΩ)`                                             |               |
|        **`R3`**        |    **`5,6 kΩ`**    | **[[Rezistorul si Rezistenta de Sarcina]]                                                                                                                                                                                                                                                               | Rezistența de sarcină]]** (*load*): consumatorul conectat între ieșirea AO (nod `7`) și masă (`0`). | `R4 (5,6 kΩ)` |
|        **`R1`**        |    **`6,8 kΩ`**    | **Rezistor de compensare offset** (pentru **Inversor**): conectat la pinul `3` (`+`) spre masă când `S2` e jos. Are valoarea $\approx R_5 \parallel R_4 = 6,67\text{ k}\Omega$ pentru a anula efectul curentului de polarizare $I_B$ ([[Parametri Reali ai AO (Offset, Saturatie, Banda de Trecere)]]). |                                            `R3 (6,8 kΩ)`                                            |               |
|        **`R2`**        |    **`6,8 kΩ`**    | **Rezistor de compensare offset** (pentru **Neinversor**): pus în serie cu semnalul de intrare spre pinul `3` (`+`) când `S2` e sus, cu exact același rol de egalizare a rezistențelor ($6,8\text{ k}\Omega$) pe cele două intrări!                                                                     |                                      `R5 (6,8 kΩ)` *(Fig. 10)*                                      |               |
|     **`S1`, `S2`**     | **SPDT (`Space`)** | **Comutatoare sincronizate** pe aceeași tastă **`Space`**: cu o singură apăsare mută simultan intrarea și masa între pinul `-` și pinul `+`, schimbând circuitul din Inversor în Neinversor!                                                                                                            |                                        `J1 (A)` și `S1 (B)`                                         |               |
|       **`XFG1`**       |  **Gen. Funcții**  | Sursa de semnal sinusoidal ($10\text{ mV}$, $1\text{ kHz}$) pentru vizualizarea formelor de undă pe osciloscop ([[Generatorul de Functii (XFG1)]]).                                                                                                                                                     |                                               `XFG1`                                                |               |
|        **`V1`**        |   **`12 V` DC**    | Sursa DC folosită **doar** pentru analiza **DC Sweep** (ridicarea caracteristicii statice de transfer între `-7V` și `+7V`, ca în Fig. 8 din PDF).                                                                                                                                                      |                                        `V3 (12V)` *(Fig. 8)*                                        |               |
|       **`XSC1`**       |   **Osciloscop**   | **Ch A (`+`)** la nodul `9` (**intrare**, fir negru); **Ch B (`+`)** la nodul `7` (**ieșire**, fir albastru); ambele **`-`** la masă ([[Osciloscopul (XSC1)]]).                                                                                                                                         |                                               `XSC1`                                                |               |
|       **`XMM1`**       |   **Multimetru**   | Voltmetru DC în paralel cu ieșirea (nod `7` și masă) — util pentru citirea tensiunii de offset $U_{O,OS}$ sau a tensiunii DC la ieșire ([[Multimetrul (XMM1)]]).                                                                                                                                        |                                               `XMM1`                                                |               |

---

## 2. Cum comuți între Inversor și Neinversor (1 singură tastă: `Space`!)

Pentru că **ambele comutatoare `S1` și `S2` au `Key = Space`**, ele se mișcă **împreună**:

| Configurație | Poziția `S1` | Poziția `S2` | Unde intră semnalul (`nod 9`)? | Unde merge cealaltă ramură? | Amplificare |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **[[Lab 04a - Amplificatorul Inversor\|Inversor]]** *(ca în screenshot!)* | **SUS** | **JOS** | Prin `R5 (10k)` la pinul **`2` (`-`)** | Pinul **`3` (`+`)** prin `R1 (6,8k)` la **GND** | **$A = -\frac{R_4}{R_5} = -2$** |
| **[[Lab 04b - Amplificatorul Neinversor\|Neinversor]]** *(apeși `Space`!)* | **JOS** | **SUS** | Prin `R2 (6,8k)` la pinul **`3` (`+`)** | `R5 (10k)` la **GND** (divizor cu `R4` la pin `2`) | **$A = 1 + \frac{R_4}{R_5} = +3$** |

---

## 3. Atenție la intrare în Multisim (`V1` vs `XFG1`)!

> [!danger] Detaliu practic CRUCIAL pentru examen!
> Uită-te în partea stângă a screenshot-ului tău (`Schema_Lab04.png`):
> - Acum la nodul de intrare `9` este conectată sursa continuă **`V1 = 12V`**, iar **`XFG1`** este deconectat!
> - Dacă dai `Run` așa cum e în poză, aplici $+12\text{ V}$ continuu la intrare $\Rightarrow$ AO intră instant în **saturație** ($\approx -11,1\text{ V}$ la inversor / $+11,1\text{ V}$ la neinversor), și pe osciloscop vei vedea doar **linii drepte**!
> - **Pentru vizualizarea sinusoidei pe osciloscop (cerința de examen!)**:
>   1. **Deconectezi (sau ștergi) firul de la `V1`** spre nodul `9`.
>   2. **Conectezi borna `+` a lui `XFG1`** la nodul `9` (`COM` e deja la GND!).
>   3. Setezi `XFG1` pe **Sinusoidal, `1 kHz`, `10 mVp`** (sau de ex. `1 Vp` — orice sub `3 V` ca să nu satureze).
>   4. Pornești simularea și apeși **`Space`** ca să arăți profesorului pe loc cum se trece din Inversor (`-2`, defazat $180^\circ$) în Neinversor (`+3`, în fază $0^\circ$)!

---

## 4. Continuă studiul Lab 04
1. Detalii și forme de undă Inversor: [[Lab 04a - Amplificatorul Inversor]]
2. Detalii și forme de undă Neinversor: [[Lab 04b - Amplificatorul Neinversor]]
3. Comparație & simulare examen oral: [[Lab 04 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- De ce sunt legate ambele comutatoare `S1` și `S2` la aceeași tastă `Space`?
> Pentru a putea trece cu o singură apăsare din **Inversor** (`S1` sus, `S2` jos) în **Neinversor** (`S1` jos, `S2` sus), fără riscul de a lăsa ambele intrări la semnal sau ambele la masă!

> [!question]- Ce se întâmplă în schema ta dacă uiți sursa `V1 = 12V` conectată și pornești simularea pe osciloscop?
> Aplici $+12\text{ V}$ DC la intrare (cu mult peste domeniul liniar $\pm 5\text{ V}$ / $\pm 3,3\text{ V}$), deci AO intră în saturație și pe osciloscop apar două linii continue orizontale ($+12\text{ V}$ pe Ch A și $-11,1\text{ V}$ sau $+11,1\text{ V}$ pe Ch B), nu sinusoide!
