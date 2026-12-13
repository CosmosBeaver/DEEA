---
tags:
  - baza-teoretica
  - instrument
  - multisim
---

# Osciloscopul (`XSC1`) — Conectare și Citire

← Înapoi la [[00_Cuprins_DEEA]]

Osciloscopul afișează **forma de undă a tensiunii în timp**, $u(t)$. Este instrumentul principal cerut în toate cele 3 subiecte din `Test_DEEA_Lab.pdf`!

---

## 1. Principii de conectare în Multisim

Osciloscopul cu 2 canale (`XSC1`) are:
- **Canalul A (`+` și `-`)** — folosit în Lab 03 pentru a vizualiza **tensiunea de ieșire** a redresorului.
- **Canalul B (`+` și `-`)** — folosit în Lab 04 și Lab 05 pentru a compara intrarea cu ieșirea simultan.
- **`G` (Ground)** — referința internă (se lasă conectată sau se leagă borna `-` a canalului la masa circuitului).

> [!important] Regula de conectare pentru Lab 03 (1 canal)
> - Borna **`+` a Canalului A** → la ieșirea pozitivă a punții (pinul `2` al `1B4B42`, înainte de `K0` ca să măsoare mereu ieșirea redresorului, inclusiv în gol!).
> - Borna **`-` a Canalului A** → la **masa circuitului (GND)** / borna `-` a punții (pinul `3`).

> [!important] Regula de conectare pentru Lab 04 și Lab 05 (2 canale simultan: Intrare vs Ieșire)
> - **Canalul A (`+`)** → la **intrarea circuitului** (nodul `9` în [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)|Lab 04]]), **`-`** la **GND**.
> - **Canalul B (`+`)** → la **ieșirea circuitului** (pinul `6` / nodul `7` în Lab 04), **`-`** la **GND**.
> - *Sfat vizual în Multisim*: colorează firele diferit (de ex. negru pentru intrare/Ch A, albastru pentru ieșire/Ch B) — osciloscopul colorează traseele pe ecran exact cu culoarea firelor conectate la fiecare canal!

---

## 2. Setările esențiale ale ecranului

1. **Timebase (axa orizontală — Timp)**:
   - Exprimată în `ms/Div` (milisecunde pe pătrățel/diviziune).
   - În Lab 03: **`5 ms/Div`**. Deoarece perioada tensiunii redresate este $T = 10\text{ ms}$, o perioadă completă ocupă exact **2 diviziuni** pe orizontală!

2. **Channel Scale (axa verticală — Tensiune)**:
   - Exprimată în `V/Div` sau `mV/Div`.
   - În Lab 03 (pe cuplaj DC): **`10 V/Div`** (un vârf de $\approx 16,8\text{ V}$ urcă la $1,68$ diviziuni deasupra axei de 0).
   - Pe cuplaj AC (pentru a face „zoom” pe ondulații mici): scădem scala la **`500 mV/Div`** (pentru `C1_R2`) sau chiar **`5 mV/Div`** (pentru `C2_R1`).

3. **Cuplajul canalului: `DC` vs `AC` vs `0` (CRUCIAL la examen!)**:
   - **`0` (GND)**: arată linia de $0\text{ V}$ (util ca să știi unde e referința pe ecran).
   - **`DC` (Direct Coupling)**: arată **tot semnalul** (componenta continuă $U_O$ + componenta ondulatorie).
     - *Când îl folosești?* Ca să vezi forma reală față de $0\text{ V}$ și să măsori valoarea de vârf **$U_{om}$**.
   - **`AC` (Alternating Coupling)**: introduce un condensator serie intern care **blochează componenta continuă ($U_O$)** și lasă să treacă **doar ondulația**, centrată pe $0\text{ V}$!
     - *De ce e genial?* Când ai o tensiune de $15,7\text{ V}$ cu o ondulație de doar $14\text{ mV}$ (`RB_PM_C2_R1`), pe **DC** la `10 V/Div` vezi o simplă linie dreaptă (ondulația e invizibilă!). Comutând pe **AC**, eliminăm cei $15,7\text{ V}$ și putem micșora scala la `5 mV/Div` pentru a vedea și măsura precis **$U_{o\sim vv} = 14\text{ mV}$**!

4. **Cursoarele (`T1`, `T2`, `VA1`, `VA2`)**:
   - Tragi cursorul roșu (`1`) pe un maxim și cursorul albastru (`2`) pe următorul maxim (sau pe minim):
     - **`T2 - T1`**: îți dă **perioada $T$** (între două vârfuri consecutive: $10\text{ ms}$) sau durata de descărcare (între un vârf și minimul următor: ex. $8\text{ ms}$ $\Rightarrow$ durata de conducție $t_1 = 10 - 8 = 2\text{ ms}$!).
     - **`VA1` / `VA2`**: valoarea tensiunii în punctul respectiv (pe DC, maximul e $U_{om}$).
     - **`VA2 - VA1`**: diferența de tensiune între maxim și minim $\Rightarrow$ modulul ei este **$U_{o\sim vv}$**!

---

## 3. Citirea simultană pe 2 canale (Lab 04: Amplificare și Defazaj)

Când vizualizezi simultan **intrarea (Ch A)** și **ieșirea (Ch B)** unui amplificator cu AO:
1. **Atenție la scalele diferite (`V/Div`)!**
   - În Lab 04, intrarea are $U_{im} = 10\text{ mV}$, iar ieșirea are $20\text{ mV}$ (inversor) sau $30\text{ mV}$ (neinversor).
   - Dacă pui **Ch A pe `5 mV/Div`** și **Ch B pe `10 mV/Div`**, cele două sinusoide vor arăta *vizual la fel de înalte* (ambele 2 pătrățele!), dar **amplitudinea reală a ieșirii este dublă**! Citește întotdeauna valorile reale din **`VA1` / `VB1`** sau înmulțește pătrățelele cu scala fiecărui canal!
2. **Identificarea defazajului (fazei) dintr-o privire**:
   - **Defazaj $180^\circ$ (Inversor)**: când semnalul de intrare (Ch A) este la **maxim (+)**, semnalul de ieșire (Ch B) este simultan la **minim (-)** („în oglindă” față de axa orizontală).
   - **Defazaj $0^\circ$ / Sinfazat (Neinversor)**: ambele semnale ating maximul și minimul **în același moment** (trec prin zero crescător împreună).

---

## 4. Modul `B/A` (X–Y): Caracteristica de Transfer / Bucla de Histerezis (Lab 05)

Pe panoul de jos al osciloscopului, lângă butonul **`Y/T`** (tensiune în funcție de timp), există butonul **`B/A`**:
- În modul **`B/A`**, axa orizontală NU mai este timpul, ci **Canalul A (intrarea $u_i$)**, iar axa verticală este **Canalul B (ieșirea $u_o$)**!
- Astfel osciloscopul desenează direct **caracteristica de transfer $u_o = f(u_i)$** în timp real!
- În **[[Lab 05a - Comparator Nefixat vs Fixat (CH_I_O si CH_I_F)|Lab 05]]**, apăsând `B/A` vezi imediat **bucla dreptunghiulară de histerezis**:
  - Lățimea dreptunghiului pe orizontală (între liniile verticale) îți arată direct pragurile **$U_{PL}$** și **$U_{PH}$** (ex. $-2,4\text{ V}$ și $+2,4\text{ V}$)!
  - Înălțimea dreptunghiului pe verticală îți arată direct nivelurile de ieșire **$U_{OL}$** și **$U_{OH}$** (ex. $-11,1\text{ V}$ și $+11,1\text{ V}$)!

---

## Cum spui la oral
> „Osciloscopul se conectează în paralel cu nodurile măsurate, cu bornele `-` la masă. În Lab 03 folosim un canal (pe **DC** pentru valoarea de vârf și pe **AC** cu scală mică pentru ondulație). În Lab 04 și Lab 05 folosim ambele canale — **Ch A pe intrare** și **Ch B pe ieșire** — în modul **`Y/T`** pentru a compara formele de undă și fazele, iar în Lab 05 putem comuta și pe modul **`B/A`** pentru a vizualiza direct bucla de histerezis $u_o = f(u_i)$ cu pragurile $U_{PL}$ și $U_{PH}$.”

---

## Legături utile
- Ce mărim măsoară osciloscopul: [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]
- Celelalte aparate: [[Multimetrul (XMM1)]], [[Generatorul de Functii (XFG1)]]
- Exemple reale de ecrane: [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)]], [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]], [[Lab 04a - Amplificatorul Inversor]], [[Lab 04b - Amplificatorul Neinversor]], [[Lab 05a - Comparator Nefixat vs Fixat (CH_I_O si CH_I_F)]]

---

## Autoverificare

> [!question]- La varianta cu filtru mare (`C2 = 1000 μF`, `R1 = 10 kΩ`), de ce pe modul DC vedem o linie dreaptă orizontală, dar pe modul AC vedem dinți de fierăstrău?
> Ondulația are doar $14\text{ mV}$ ($0,014\text{ V}$) peste o tensiune continuă de $15,7\text{ V}$. La scala de `10 V/Div` (necesară ca să încapă $15,7\text{ V}$ pe ecran), $0,014\text{ V}$ este invizibil cu ochiul liber. Modul **AC** scade componenta continuă ($15,7\text{ V}$), permițând zoom la `5 mV/Div`.

> [!question]- Cum afli durata de conducție $t_1$ a diodelor din ecranul osciloscopului cu filtru capacitiv?
> Pui cursorul 1 pe un **maxim** (începutul descărcării) și cursorul 2 pe **minimul** imediat următor (sfârșitul descărcării). Diferența `T2 - T1` este durata de descărcare ($t_2$). Cum o perioadă redresată are $T = 10\text{ ms}$, durata de conducție (încărcare) este $t_1 = T - t_2$ (ex. $10\text{ ms} - 8\text{ ms} = 2\text{ ms}$).
