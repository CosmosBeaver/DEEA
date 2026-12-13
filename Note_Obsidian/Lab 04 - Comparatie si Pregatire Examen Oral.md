---
tags:
  - lab04
  - examen
  - comparatie
---

# Lab 04 — Comparație și Pregătire Examen Oral

← Înapoi la [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]] | [[00_Cuprins_DEEA]]

Această notiță acoperă punctual **toate cele 4 cerințe ale Subiectului 2** din `Test_DEEA_Lab.pdf`, bazate pe schema ta de laborator (`Schema_Lab04.png`).

---

## 1. Tabel Comparativ: Inversor vs. Neinversor (Aceleași rezistoare `R4 = 20 kΩ`, `R5 = 10 kΩ`)

| Caracteristică | [[Lab 04a - Amplificatorul Inversor\|Amplificator Inversor]] | [[Lab 04b - Amplificatorul Neinversor\|Amplificator Neinversor]] |
| :--- | :---: | :---: |
| **Poziție `S1` / `S2` (`Space`)** | `S1` = **SUS**, `S2` = **JOS** *(ca în poză)* | `S1` = **JOS**, `S2` = **SUS** *(apeși `Space`)* |
| **Unde intră semnalul $u_i$** | Prin `R5 (10 kΩ)` la pinul **`-` (`2`)** | Prin `R2 (6,8 kΩ)` la pinul **`+` (`3`)** |
| **Tipul reacției (`R4 = 20 kΩ`)** | **Reacție negativă** (la pinul `-`) | **Reacție negativă** (la pinul `-`) |
| **Potențialul pinului `-` (`2`)** | $v_- \approx 0\text{ V}$ (**masă virtuală**) | $v_- \approx u_i$ (**urmărește intrarea**) |
| **Formula amplificării $A_{UR0}$** | **$-\dfrac{R_4}{R_5} = -2$** | **$1 + \dfrac{R_4}{R_5} = +3$** |
| **Câștig în decibeli $G_{UR0}$** | $6,02\text{ dB}$ | $9,54\text{ dB}$ |
| **Defazaj ieșire vs. intrare** | **$180^\circ$ (în opoziție de fază / inversat)** | **$0^\circ$ (sinfazat / în fază)** |
| **Ieșire pentru $U_{im} = 10\text{ mV}$** | **$U_{om} = 20\text{ mV}$** (inversat) | **$U_{om} = 30\text{ mV}$** (în fază) |
| **Nivel de saturație $U_{Osat}$** | $\pm 11,12\text{ V}$ *(identic!)* | $\pm 11,12\text{ V}$ *(identic!)* |
| **Domeniu liniar intrare $U_{im,max}$** | **$\pm 5\text{ V}$** *(mai larg)* | **$\pm 3,29\text{ V}$** *(mai îngust, saturează mai devreme)* |
| **Bandă de trecere $f_{sr}$ (simulat)** | $316\text{ kHz}$ | $330\text{ kHz}$ |
| **Rezistența de intrare $R_{in}$** | Mică/moderată ($\approx R_5 = 10\text{ k}\Omega$) | **Foarte mare** (teoretic $\infty$) |

---

## 2. Checklist-ul Exact de Examen (`Test_DEEA_Lab.pdf` — Subiectul 2)

### Cerința 1: *Configurarea amplificatorului de tip inversor și adăugarea osciloscopului în schemă*
- [ ] Deconectezi sursa DC `V1` de la intrare și legi **`XFG1 (+)`** la nodul `9` (`COM` la masă), setat pe **sinusoidal, `10 mV`, `1 kHz`**.
- [ ] Verifici comutatoarele pentru **Inversor**: `S1` = **SUS** (intrare spre `R5`), `S2` = **JOS** (pin `+` prin `R1` la masă).
- [ ] Conectezi **[[Osciloscopul (XSC1)|osciloscopul `XSC1`]]**:
  - **Canal A (`+`)** la **intrare** (nod `9`), **`-`** la GND.
  - **Canal B (`+`)** la **ieșire** (pin `6` / nod `7`), **`-`** la GND.

### Cerința 2: *Explicați pe scurt funcționarea circuitului*
- AO `741` este alimentat simetric ($\pm 12\text{ V}$ prin `V3`/`V2`) și lucrează în **buclă închisă de reacție negativă** prin `R4 = 20 kΩ`.
- Reacția negativă face câștigul stabil și dependent doar de rezistoare (`R4` și `R5`), bazându-se pe $I_+ = I_- = 0$ și $v_- \approx v_+$.
- `R1` / `R2` ($6,8\text{ k}\Omega \approx R_5 \parallel R_4$) compensează curenții de polarizare pentru a reduce tensiunea de offset la ieșire, iar `R3 = 5,6 kΩ` este rezistența de sarcină.

### Cerința 3: *Vizualizarea și interpretarea formelor de undă ale semnalelor de intrare și ieșire pe osciloscop*
- Setezi `Timebase = 200 μs/Div`, `Ch A = 5 mV/Div`, `Ch B = 10 mV/Div` (sau ambele `10 mV/Div`), cuplaj `DC`.
- Arăți profesorului pe ecran:
  1. **Raportul amplitudinilor**: $U_{om} = 20\text{ mV}$, $U_{im} = 10\text{ mV} \Rightarrow |A_{UR0}| = 20/10 = 2$.
  2. **Relația de fază**: când intrarea (Ch A) are maxim pozitiv, ieșirea (Ch B) are minim negativ $\Rightarrow$ **defazaj $180^\circ$ (inversor)**.

### Cerința 4: *Configurarea amplificatorului de tip neinversor și interpretarea formelor de undă*
- Apeși o dată **`Space`** (`S1` trece jos $\to$ `R5` la masă; `S2` trece sus $\to$ semnalul intră prin `R2` la pinul `+`).
- Ajustezi scala pe Ch B (ex. `20 mV/Div`) și arăți:
  1. **Raportul amplitudinilor**: $U_{om} = 30\text{ mV}$, $U_{im} = 10\text{ mV} \Rightarrow A_{UR0} = 1 + R_4/R_5 = +3$.
  2. **Relația de fază**: ambele sinusoide ating maximul și minimul simultan $\Rightarrow$ **sinfazate ($0^\circ$, neinversor)**.

---

## 3. Discurs „Model” de 1–2 Minute pentru Examenul Oral

> „Schema realizează atât amplificatorul de c.c. de tip inversor, cât și pe cel neinversor folosind amplificatorul operațional `741`, alimentat simetric cu $+12\text{ V}$ (`V3` la pin `7`) și $-12\text{ V}$ (`V2` la pin `4`) pentru a permite semnalului de ieșire să varieze simetric, atât pozitiv cât și negativ. Ambele montaje folosesc **reacție negativă** prin rezistorul `R4 = 20 kΩ` conectat între ieșire și intrarea inversoare, ceea ce stabilizează amplificarea astfel încât să depindă doar de rezistoarele `R4` și `R5 = 10 kΩ`. Rezistoarele `R1` și `R2` de $6,8\text{ k}\Omega$ ($\approx R_5 \parallel R_4$) au rolul de a reduce tensiunea de offset la ieșire, iar `R3 = 5,6 kΩ` este sarcina.
>
> De la generatorul de funcții `XFG1` aplicăm un semnal sinusoidal de $10\text{ mV}$ și $1\text{ kHz}$, vizualizând intrarea pe Canalul A și ieșirea pe Canalul B al osciloscopului. În poziția de **inversor** (`S1` sus, `S2` jos), semnalul intră prin `R5` la borna `-`, borna `+` este la masă prin `R1`, iar amplificarea este $A_{UR0} = -R_4/R_5 = -2$: pe osciloscop vedem ieșirea de $20\text{ mV}$, **defazată cu $180^\circ$** față de intrare.
>
> Apăsând `Space`, comutăm în **neinversor** (`S1` pune `R5` la masă, `S2` duce semnalul prin `R2` la borna `+`). Acum amplificarea este $A_{UR0} = 1 + R_4/R_5 = +3$: pe osciloscop vedem ieșirea de $30\text{ mV}$, **în fază (sinfazată, $0^\circ$)** cu semnalul de intrare. În ambele cazuri, amplificarea rămâne liniară până când ieșirea atinge nivelurile de saturație ale AO, de aproximativ $\pm 11,1\text{ V}$.”

---

## 4. Întrebări frecvente ale profesorului la oral (Autoverificare)

> [!question]- 1. De ce ai două surse de alimentare (`V2` și `V3` de $12\text{ V}$) și nu una singură?
> Pentru că amplificăm un semnal alternativ centrat pe $0\text{ V}$ care are atât valori pozitive, cât și negative! Alimentarea simetrică $+12\text{ V}$ / $-12\text{ V}$ permite ieșirii să oscileze simetric între $-11,1\text{ V}$ și $+11,1\text{ V}$.

> [!question]- 2. Ce rol au rezistoarele `R1` și `R2` de $6,8\text{ k}\Omega$? Ce se întâmplă dacă le scoți (pui fir direct)?
> Ele egalează rezistența echivalentă văzută de borna `+` cu cea văzută de borna `-` ($R_5 \parallel R_4 = 6,67\text{ k}\Omega$), anulând eroarea dată de curenții de polarizare $I_B$. Dacă le înlocuiești cu fir direct, circuitul amplifică la fel ca semnal AC, dar **tensiunea de offset la ieșire crește** (de la $3,39\text{ mV}$ la $4,54\text{ mV}$).

> [!question]- 3. Dacă schimbăm rezistența de sarcină `R3` (de ex. de la $5,6\text{ k}\Omega$ la $1,5\text{ k}\Omega$), se schimbă amplificarea sau tensiunea de offset?
> **Nu** (atâta timp cât nu e o sarcină exagerat de mică încât să limiteze curentul maxim de ieșire al lui `741`)! Datorită reacției negative, rezistența de ieșire a amplificatorului este foarte mică, deci nici amplificarea ($-2$ / $+3$), nici offsetul nu depind de `R3`.

> [!question]- 4. Care dintre cele două montaje (inversor sau neinversor) intră mai repede în saturație dacă mărim treptat amplitudinea de la `XFG1`?
> **Neinversorul!** Ambele au același plafon de saturație ($\pm 11,1\text{ V}$), dar neinversorul are amplificare mai mare (`+3` vs `-2`), deci atinge saturația deja la o intrare de $\approx \pm 3,3 - 3,7\text{ V}$, pe când inversorul rezistă liniar până la $\approx \pm 5 - 5,5\text{ V}$.

> [!question]- 5. Ce se întâmplă dacă mărim frecvența de la `XFG1` de la $1\text{ kHz}$ la $500\text{ kHz}$ sau $1\text{ MHz}$?
> Depășim **banda de trecere** a amplificatorului ($\approx 316 - 330\text{ kHz}$), deci **amplitudinea semnalului de ieșire scade** (se atenuează cu $-20\text{ dB/decadă}$) și apare un defazaj suplimentar!
