---
tags:
  - lab03
  - examen
  - comparatie
---

# Lab 03 — Comparație și Pregătire Examen Oral

← Înapoi la [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]] | [[00_Cuprins_DEEA]]

Această notiță răspunde punctual la **toate cele 4 cerințe ale Subiectului 1** din `Test_DEEA_Lab.pdf`!

---

## 1. Tabel Comparativ Complet (Toate cele 4 variante din Lab 03)

| Parametru (Simulare) | a) În gol (`RB_PM_OO`) | b) În sarcină (`RB_PM_R1`) | c) Filtru mic (`C1_R2`) | d) Filtru mare (`C2_R1`) |
| :--- | :---: | :---: | :---: | :---: |
| **Configurație** | Fără $C$, fără $R$ | $R_1 = 10\text{ k}\Omega$ | $C_1 = 100\ \mu\text{F}$, $R_2 = 1\text{ k}\Omega$ | $C_2 = 1000\ \mu\text{F}$, $R_1 = 10\text{ k}\Omega$ |
| **Constanta $\tau = RC$** | — | — | $100\text{ ms}$ | $10.000\text{ ms}$ ($10\text{ s}$) |
| **Forma de undă (DC)** | Arce pozitive ($0 \to 16,8\text{ V}$) | Arce pozitive ($0 \to 16,2\text{ V}$) | Dinți de fierăstrău sus | Linie dreaptă (DC curat) |
| **Valoare de vârf $U_{om}$** | $16,8\text{ V}$ | $16,2\text{ V}$ | $15,5\text{ V}$ | $15,7\text{ V}$ |
| **Valoare medie $U_O$ (DC)** | **$10,65\text{ V}$** | **$10,19\text{ V}$** | **$14,94\text{ V}$** | **$15,69\text{ V}$** |
| **Ondulație $U_{o\sim vv}$** | $16,8\text{ V}$ | $16,2\text{ V}$ | **$1,2\text{ V}$** | **$14\text{ mV}$** ($0,014\text{ V}$) |
| **Ondulație ef. $U_{oef\sim}$ (AC)** | $5,22\text{ V}$ | $5,08\text{ V}$ | **$370,5\text{ mV}$** | **$4,3\text{ mV}$** |
| **Factor de ondulație $r$** | **$0,49$** | **$0,50$** | **$0,024$** | **$0,00025$** |
| **Cădere pe o diodă $U_{AKm}$** | $0,085\text{ V}$ | $0,385\text{ V}$ | $0,735\text{ V}$ | $0,635\text{ V}$ |
| **Durata conducției $t_1$** | $\approx 10\text{ ms}$ | $\approx 10\text{ ms}$ | $2\text{ ms}$ | $1,6\text{ ms}$ |

---

## 2. Checklist-ul Exact de Examen (`Test_DEEA_Lab.pdf`)

### Cerința 1: *Adăugarea punții redresoare PM 1B4B42 și a instrumentelor (osciloscop și multimetru) la circuit*
- [ ] Pinii AC (`4` și `1`) ai punții `1B4B42` → la sursa `V1` (**NU legi `V1` la GND!**).
- [ ] Pinul `+` DC (`2`, sus) → la `XSC1` Ch A `+`, `XMM1` `+` și intrarea lui `K0`.
- [ ] Pinul `-` DC (`3`, jos) → la GND (împreună cu `-` de la `XSC1` și `XMM1`).
- Detalii: [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]], [[Osciloscopul (XSC1)]], [[Multimetrul (XMM1)]].

### Cerința 2: *Explicați pe scurt funcționarea circuitului*
- Sursa furnizează tensiune alternativă sinusoidală ($U_{sm} = 16,97\text{ V}$, $U_s = 12\text{ V}$, $50\text{ Hz}$).
- Puntea `1B4B42` are 4 diode: câte 2 diode conduc pe fiecare semialternanță astfel încât curentul prin ieșire are **mereu același sens** ([[Redresare si Puntea Redresoare (Graetz)]]).
- Frecvența la ieșire se dublează la **$100\text{ Hz}$** ($T = 10\text{ ms}$).
- Condensatorul în paralel se încarcă rapid spre vârf și se descarcă lent prin sarcină, netezind ondulațiile ([[Condensatorul si Filtrul Capacitiv]]).

### Cerința 3: *Vizualizarea formelor de undă ale semnalului de ieșire, cu osciloscopul, pentru diversele scheme*
- Pornești simularea cu `Timebase = 5 ms/Div`, `Channel A = 10 V/Div`, cuplaj **`DC`**:
  - Comuți `K0`, `K1`, `K2`, `K3` prin cele 4 variante și arăți cum forma de undă trece din arce pozitive → dinți de fierăstrău → linie dreaptă!
- Pentru a măsura ondulația $U_{o\sim vv}$ la variantele cu filtru, comuți Canalul A pe **`AC`** și scazi scala verticală (`500 mV/Div` la `C1_R2`, `5 mV/Div` la `C2_R1`), apoi folosești cursoarele `1` și `2`.

### Cerința 4: *Comparație între funcționarea circuitului în gol, în sarcină, cu filtru capacitiv*
- **În gol vs În sarcină (fără filtru)**:
  - Forma de undă și factorul de ondulație ($r \approx 0,49$) rămân la fel (nu există filtrare).
  - Tensiunea scade ușor în sarcină ($U_O: 10,65 \to 10,19\text{ V}$) din cauza căderii mai mari de tensiune pe diodele reale ($U_{AKm}$ crește de la $0,085\text{ V}$ la $0,385\text{ V}$).
- **Fără filtru vs Cu filtru capacitiv**:
  - **Tensiunea medie $U_O$ crește** mult (de la $\sim 10,2\text{ V}$ la $14,9 - 15,7\text{ V}$, aproape de vârf!).
  - **Ondulațiile și factorul $r$ scad dramatic** (de la $r \approx 0,5$ la $0,024$ și apoi la $0,00025$).
  - **Cu cât $C$ și $R_L$ sunt mai mari** ($\tau = R_L \cdot C$ mare), cu atât condensatorul se descarcă mai lent, ondulația e mai mică, $U_O$ e mai mare, iar durata de conducție $t_1$ a diodelor e mai scurtă.

---

## 3. Discurs „Model” de 1–2 Minute pentru Examenul Oral

> „Acest circuit este un redresor bialternanță în punte cu filtru capacitiv. La intrare aplicăm o tensiune alternativă sinusoidală de $12\text{ V}$ efectiv ($16,97\text{ V}$ valoare de vârf) și frecvența $50\text{ Hz}$. Puntea `1B4B42` conține 4 diode: pe semialternanța pozitivă conduc două diode diagonal opuse, iar pe semialternanța negativă celelalte două, astfel încât tensiunea la ieșire este mereu pozitivă și are frecvența dublă, de $100\text{ Hz}$ (perioada $10\text{ ms}$).
>
> Fără condensator (în gol), tensiunea de ieșire este pulsatorie, coboară până la zero și are valoarea medie $U_O \approx 10,65\text{ V}$ cu un factor de ondulație mare, $r \approx 0,49$. Când conectăm sarcina $R_1 = 10\text{ k}\Omega$ fără filtru, curentul prin circuit crește căderea de tensiune pe diodele reale, deci tensiunea medie scade ușor la $10,19\text{ V}$, iar ondulația rămâne mare.
>
> Când adăugăm filtrul capacitiv, condensatorul se încarcă rapid spre valoarea de vârf (diodele conduc doar un timp scurt $t_1$) și apoi se descarcă lent prin rezistența de sarcină. Tensiunea medie $U_O$ crește aproape de vârf (peste $14,9\text{ V}$), iar ondulațiile scad puternic. Comparând varianta `C1 = 100 μF, R2 = 1 kΩ` cu `C2 = 1000 μF, R1 = 10 kΩ`, produsul $R \cdot C$ crește de 100 de ori, motiv pentru care ondulația vârf-la-vârf scade de la $1,2\text{ V}$ la doar $14\text{ mV}$, iar factorul de ondulație scade de la $0,024$ la $0,00025$ — obținând practic o tensiune continuă netedă.”

---

## 4. Întrebări frecvente ale profesorului la oral (Autoverificare)

> [!question]- 1. Cum ar arăta ieșirea dacă am folosi o singură diodă (monoalternanță) în loc de punte?
> Am pierde semialternanța negativă (tensiunea ar sta la $0\text{ V}$ timp de $10\text{ ms}$ la fiecare $20\text{ ms}$), frecvența ar rămâne $50\text{ Hz}$ în loc de $100\text{ Hz}$, valoarea medie fără filtru ar fi la jumătate ($U_{sm}/\pi$), iar pentru același condensator ondulațiile ar fi de **2 ori mai mari** (pentru că timpul de descărcare între vârfuri ar fi dublu!).

> [!question]- 2. Ce citește multimetrul pe DC și ce citește pe AC?
> Pe **DC (`—`)** citește valoarea medie $U_O$ (componenta continuă utilă). Pe **AC (`~`)** blochează componenta continuă și citește valoarea efectivă a ondulației, $U_{oef\sim}$. Raportul lor dă factorul de ondulație $r = U_{oef\sim}/U_O$.

> [!question]- 3. Cum măsori ondulația de $14\text{ mV}$ pe osciloscop când semnalul e la $15,7\text{ V}$?
> Comut Canalul A de pe cuplaj **`DC`** pe cuplaj **`AC`** (care elimină cei $15,7\text{ V}$ de componentă continuă și aduce ondulația pe axa zero), apoi scad scala verticală la `5 mV/Div` și măsor diferența `VA2 - VA1` cu cursoarele.

> [!question]- 4. De ce în simulare $U_{om}$ nu este niciodată egal cu $16,97\text{ V}$?
> Pentru că diodele din puntea `1B4B42` sunt **diode reale**, nu ideale: în fiecare semialternanță conduc 2 diode în serie, deci pierdem $2 \cdot U_{AKm}$ din valoarea de vârf ($U_{om} = U_{sm} - 2 U_{AKm}$).

> [!question]- 5. Ce se întâmplă cu ondulația dacă micșorăm rezistența de sarcină $R_L$ (punem un consumator mai mare)?
> **Ondulația CREȘTE**! O rezistență $R_L$ mai mică absoarbe un curent mai mare, descărcând mai rapid condensatorul între vârfuri ($\tau = R_L \cdot C$ scade, iar $r = \frac{1}{4\sqrt{3}fCR_L}$ crește).
