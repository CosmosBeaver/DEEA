---
tags:
  - baza-teoretica
  - componenta
---

# Rezistorul și Rezistența de Sarcină ($R_L$)

← Înapoi la [[00_Cuprins_DEEA]]

## Ce este rezistorul?
Rezistorul este o componentă pasivă care se opune trecerii curentului electric. Relația dintre tensiune ($U$), curent ($I$) și rezistență ($R$) este **Legea lui Ohm**:
$$I = \frac{U}{R} \quad \Longleftrightarrow \quad U = R \cdot I$$

---

## Ce înseamnă „sarcină” ($R_L$) vs „funcționare în gol”?

Când construim un alimentator / [[Redresare si Puntea Redresoare (Graetz)|redresor]], el există pentru a alimenta un consumator (un circuit, un motor, un bec). În laborator, înlocuim acel consumator cu un rezistor numit **rezistență de sarcină ($R_L$)** (în Lab 03 avem $R_1 = 10\text{ k}\Omega$ și $R_2 = 1\text{ k}\Omega$).

> [!warning] Atenție la capcana terminologică!
> **Rezistență mică = Sarcină MARE (consum mare de curent)!**
> - $R_2 = 1\text{ k}\Omega$ trage de **10 ori mai mult curent** decât $R_1 = 10\text{ k}\Omega$ (conform $I = U/R$).
> - **Funcționare în gol** (circuit deschis la ieșire) înseamnă $R_L \to \infty$, deci curent de sarcină $I_O \approx 0$ (consumator deconectat).

---

## Efectul rezistenței de sarcină în Lab 03

1. **Fără filtru capacitiv**:
   - În gol (`RB_PM_OO`): curentul prin diode este minuscul (doar impedanța foarte mare a [[Osciloscopul (XSC1)|osciloscopului]]/[[Multimetrul (XMM1)|multimetrului]]), deci căderea de tensiune pe diode este foarte mică ($0,085\text{ V}$).
   - În sarcină (`RB_PM_R1`, $R_1 = 10\text{ k}\Omega$): prin circuit circulă curent ($I_{om} \approx 1,62\text{ mA}$), apare cădere de tensiune pe rezistența dinamică $r_d$ a [[Dioda Semiconductoare|diodelor]] (efect de divizor de tensiune între $R_1$ și $2r_d$), deci tensiunea de ieșire $U_{om}$ scade ușor (de la $16,8\text{ V}$ la $16,2\text{ V}$).

2. **Cu filtru capacitiv**:
   - [[Condensatorul si Filtrul Capacitiv|Condensatorul]] se descarcă prin $R_L$ între două vârfuri ale tensiunii.
   - Dacă $R_L$ este **mică** ($1\text{ k}\Omega$), curentul tras e mare $\Rightarrow$ condensatorul se descarcă **repede** $\Rightarrow$ **ondulații mari**!
   - Dacă $R_L$ este **mare** ($10\text{ k}\Omega$), curentul tras e mic $\Rightarrow$ condensatorul se descarcă **lent** $\Rightarrow$ **ondulații foarte mici**!

---

## Cum spui la oral
> „Rezistența de sarcină $R_L$ modelează consumatorul alimentat de redresor. O rezistență mai mică înseamnă un curent absorbit mai mare, ceea ce crește căderea de tensiune pe diode și, în prezența filtrului capacitiv, descarcă mai rapid condensatorul — mărind ondulațiile de la ieșire.”

---

## Legături utile
- Cum interacționează $R_L$ cu condensatorul: [[Condensatorul si Filtrul Capacitiv]]
- Cum intră $R_L$ în formula ondulației: [[Factorul de Ondulatie si Randamentul]]
- Aplicat în circuit: [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)]] și [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]]

---

## Autoverificare

> [!question]- Care dintre cele două rezistențe din Lab 03 ($R_1 = 10\text{ k}\Omega$ sau $R_2 = 1\text{ k}\Omega$) solicită mai mult redresorul (trage curent mai mare)?
> **$R_2 = 1\text{ k}\Omega$**. Pentru aceeași tensiune de $\sim 15\text{ V}$, $R_2$ trage $\approx 15\text{ mA}$, pe când $R_1 = 10\text{ k}\Omega$ trage doar $\approx 1,5\text{ mA}$.
