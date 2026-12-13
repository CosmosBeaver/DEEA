---
tags:
  - baza-teoretica
  - componenta
---

# Dioda Semiconductoare

← Înapoi la [[00_Cuprins_DEEA]]

## Intuiție: supapa cu sens unic
Gândește-te la o diodă ca la o **supapă (valvă) de sens unic** pe o țeavă de apă:
- Dacă împingi curentul în sensul săgeții (**de la Anod la Catod**), supapa se deschide și curentul trece.
- Dacă încerci să împingi curentul invers (**de la Catod spre Anod**), supapa se blochează și curentul este oprit.

```text
   Anod (A, +)       Catod (K, -)
  ------------+|>|------------
               săgeata arată sensul curentului permis
```

---

## Cele două regimuri de funcționare

1. **Polarizare directă (Conducție / ON)**:
   - Potențialul Anodului este mai mare decât al Catodului ($V_A > V_K$).
   - Pentru o diodă reală cu **Siliciu (Si)**, ea începe să conducă serios când tensiunea directă $U_{AK}$ depășește **tensiunea de prag** ($U_\gamma \approx 0,6 - 0,7\text{ V}$).
   - **Atenție**: la curenți foarte mici (de exemplu, în [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)|funcționarea în gol]]), căderea de tensiune pe diodă $U_{AKm}$ este mult mai mică ($\approx 0,085\text{ V}$ în Lab 03)! Cu cât curentul prin diodă crește, cu atât crește și $U_{AKm}$ spre $\sim 0,6 - 0,75\text{ V}$.

2. **Polarizare inversă (Blocare / OFF)**:
   - Potențialul Catodului este mai mare decât al Anodului ($V_K > V_A$).
   - Dioda se comportă aproape ca un **întrerupător deschis** ($I \approx 0$).

---

## Diodă ideală vs Diodă reală (Important pentru Lab 03!)

- **Dioda ideală**: când conduce, are cădere de tensiune $U_{AK} = 0\text{ V}$ și rezistență $0\ \Omega$. (Formulele teoretice simple, precum $U_O = \frac{2U_{sm}}{\pi}$, presupun diode ideale!).
- **Dioda reală** (simulată în Multisim în [[Redresare si Puntea Redresoare (Graetz)|puntea PM 1B4B42]]):
  - „Furǎ” o parte din tensiunea de la intrare ($U_{AKm} > 0$).
  - Are o **rezistență dinamică ($r_d$)** în conducție, care apare în calculele pentru [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)|redresorul în sarcină]]:
$$r_d = \frac{U_{AKm}}{I_{om}}$$
  - Deoarece într-o punte redresoare conduc **2 diode în serie** în fiecare semialternanță, pierderea totală de tensiune la vârf este $2 \cdot U_{AKm}$, deci:
$$U_{AKm} = \frac{U_{sm} - U_{om}}{2}$$

> [!important] De ce diferă simularea de teorie în Lab 03?
> Exact din cauza diodelor reale! În simulare, $U_{om}$ este mereu mai mic decât $U_{sm} = 16,97\text{ V}$, deoarece pe cele două diode aflate simultan în conducție cade tensiunea $2 \cdot U_{AKm}$.

---

## Cum spui la oral
> „Dioda este un dispozitiv semiconductor care permite trecerea curentului într-un singur sens, de la anod la catod (polarizare directă), și îl blochează în sens invers. La o diodă reală, în conducție apare o cădere de tensiune $U_{AK}$ (până spre $0,6 - 0,7\text{ V}$ la curenți mari) și o rezistență dinamică $r_d$, motiv pentru care tensiunea de vârf de la ieșire $U_{om}$ este întotdeauna puțin mai mică decât cea de la intrare $U_{sm}$.”

---

## Legături utile
- 4 diode legate împreună formează puntea: [[Redresare si Puntea Redresoare (Graetz)]]
- Cum se vede căderea $U_{AKm}$ în simulare: [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)]]

---

## Autoverificare

> [!question]- De ce în formula $U_{AKm} = \frac{U_{sm} - U_{om}}{2}$ împărțim diferența la 2?
> Pentru că într-o [[Redresare si Puntea Redresoare (Graetz)|punte redresoare]], curentul trece în fiecare semialternanță prin **două diode conectate în serie**. Diferența $U_{sm} - U_{om}$ reprezintă căderea totală pe ambele diode.

> [!question]- Ce se întâmplă cu $U_{AKm}$ când trecem de la ieșirea în gol la conectarea unei sarcini mari (curent mai mare)?
> $U_{AKm}$ **crește** (de ex. în Lab 03 crește de la $0,085\text{ V}$ în gol, la $0,385\text{ V}$ pe $10\text{ k}\Omega$, și până la $0,735\text{ V}$ în varianta cu impulsuri mari de curent de încărcare a condensatorului).
