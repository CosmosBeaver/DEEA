---
tags:
  - baza-teoretica
  - componenta
---

# Condensatorul și Filtrul Capacitiv

← Înapoi la [[00_Cuprins_DEEA]]

## Intuiție: rezervorul de apă (bateria tampon)
Imaginează-ți un [[Redresare si Puntea Redresoare (Graetz)|redresor fără filtru]] ca o pompă care dă jeturi de apă o dată la $10\text{ ms}$, iar între jeturi presiunea cade la zero.
Dacă pui în paralel un **rezervor de apă** (= **condensatorul $C$**):
- Când pompa împinge apă (tensiunea de la punte urcă spre vârf), rezervorul se **umple rapid** (**încărcare**).
- Când pompa scade presiunea (tensiunea din punte coboară spre zero), [[Dioda Semiconductoare|diodele]] se blochează, iar rezervorul **continuă să alimenteze** consumatorul ([[Rezistorul si Rezistenta de Sarcina|$R_L$]]), golindu-se treptat (**descărcare**).

Rezultatul: tensiunea nu mai cade la $0\text{ V}$ între impulsuri, ci rămâne aproape de valoarea de vârf, cu mici „valuri” numite **ondulații** (*ripple*)!

---

## Constanta de timp $\tau = R \cdot C$

Viteza cu care se descarcă un condensator $C$ printr-o rezistență de sarcină $R_L$ depinde de **constanta de timp $\tau$**:
$$\tau = R_L \cdot C$$

- **$\tau$ mic** ($C$ mic și/sau $R_L$ mică, ex. `C1 = 100 μF`, `R2 = 1 kΩ` $\Rightarrow \tau = 100\text{ ms}$): condensatorul pierde repede sarcină între două vârfuri $\Rightarrow$ ondulație vizibilă ($U_{o\sim vv} \approx 1,2\text{ V}$).
- **$\tau$ mare** ($C$ mare și/sau $R_L$ mare, ex. `C2 = 1000 μF`, `R1 = 10 kΩ` $\Rightarrow \tau = 10\text{ s}$): condensatorul abia apucă să se descarce în cele $10\text{ ms}$ dintre vârfuri $\Rightarrow$ tensiune aproape perfect continuă ($U_{o\sim vv} \approx 14\text{ mV}$!).

---

## Forma de undă: „dinți de fierăstrău” și durata de conducție $t_1$

```text
  u_o(t)
   ^
Uom|   /\        /\        /\      <- Încărcare rapidă (diodele conduc doar timpul t1!)
   |  /  '--.__ /  '--.__ /  '--._ <- Descărcare lentă prin R_L (diodele sunt blocate!)
   | :   :     :   :
 0 +-+---+-----+---+--------------> t
     |t1 |<------- T = 10 ms ---->|
```

> [!important] Efect subtil, foarte apreciat la oral!
> Când adăugăm condensatorul de filtrare, diodele **nu mai conduc pe toată durata celor $10\text{ ms}$**! Ele se deschid **doar pe o durată scurtă $t_1$** ($2\text{ ms}$ la `C1_R2`, respectiv $1,6\text{ ms}$ la `C2_R1`), exact atunci când tensiunea instantanee a sursei depășește tensiunea deja existentă pe condensator (+ $2 U_{AK}$). În restul perioadei, diodele sunt **blocate**, iar sarcina e alimentată exclusiv de condensator!

> [!warning] Polaritatea condensatorului electrolitic!
> Condensatoarele mari ($100\ \mu\text{F}$, $1000\ \mu\text{F}$) sunt **electrolitice (polarizate)**. În schemă, borna `+` a condensatorului trebuie conectată obligatoriu la borna `+` a ieșirii punții, iar `-` la masă (GND)!

---

## Cum spui la oral
> „Condensatorul conectat în paralel cu sarcina acționează ca un filtru de netezire a ondulațiilor. El se încarcă rapid pe durata scurtă $t_1$ cât diodele conduc, până aproape de valoarea de vârf, și apoi se descarcă lent prin rezistența de sarcină $R_L$ când diodele se blochează. Cu cât produsul $R_L \cdot C$ (constanta de timp) este mai mare, cu atât descărcarea e mai lentă, tensiunea medie $U_O$ e mai mare și ondulațiile sunt mai mici.”

---

## Legături utile
- Măsurarea calității filtrării: [[Factorul de Ondulatie si Randamentul]]
- Cele două variante cu filtru din laborator: [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]]
- Rolul sarcinii în descărcare: [[Rezistorul si Rezistenta de Sarcina]]

---

## Autoverificare

> [!question]- Ce se întâmplă cu tensiunea medie de ieșire $U_O$ când adăugăm condensatorul de filtrare?
> **Crește semnificativ!** Fără filtru, $U_O \approx 10,2\text{ V}$ (pentru că tensiunea cade la 0 între alternanțe). Cu filtru capacitiv, $U_O$ urcă aproape de valoarea de vârf ($\approx 14,9\text{ V}$ la `C1_R2` și $\approx 15,7\text{ V}$ la `C2_R1`).

> [!question]- De ce scade durata de conducție $t_1$ a diodelor atunci când mărim produsul $R \cdot C$?
> Pentru că tensiunea pe condensator scade mai puțin între vârfuri, deci tensiunea de la sursă o depășește abia chiar aproape de maximul sinusoidei, lăsând o fereastră de timp $t_1$ și mai îngustă pentru reîncărcare.
