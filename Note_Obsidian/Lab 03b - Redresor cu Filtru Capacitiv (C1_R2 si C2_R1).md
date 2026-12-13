---
tags:
  - lab03
  - variante
---

# Lab 03b — Redresor cu Filtru Capacitiv (`C1_R2` și `C2_R1`)

← Înapoi la [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]] | [[00_Cuprins_DEEA]]

În variantele `c` și `d`, conectăm un [[Condensatorul si Filtrul Capacitiv|condensator de filtrare]] în paralel cu sarcina (`K0 = 1`, `K2 = 1`). Observăm cum **creșterea capacității $C$ și a rezistenței de sarcină $R_L$** (deci a constantei de timp $\tau = R_L \cdot C$) transformă semnalul pulsatoriu într-o tensiune continuă aproape perfectă!

---

## Varianta c) `RB_PM_C1_R2` — Filtru mic + Sarcină mare

- **Configurație**: `K0 = 1`, `K2 = 1`, `K3 = 1` (**$C_1 = 100\ \mu\text{F}$**), `K1 = 2` (**$R_2 = 1\text{ k}\Omega$**).
- **Constanta de timp**: $\tau = R_2 \cdot C_1 = 1\text{ k}\Omega \times 100\ \mu\text{F} = \mathbf{100\text{ ms}}$ (de 10 ori mai mare decât $T = 10\text{ ms}$).
- **Ce vedem pe [[Osciloscopul (XSC1)|osciloscop]]**:
  - Pe **DC** (`10 V/Div`, Fig. 4): tensiunea nu mai cade la $0\text{ V}$! Rămâne sus, între $14,3\text{ V}$ și $15,5\text{ V}$, cu o ondulație vizibilă în formă de **dinți de fierăstrău** ($U_{o\sim vv} = 1,2\text{ V}$).
  - Pe **AC** (`500 mV/Div`, Fig. 5): vedem mare, clar, doar ondulația centrată pe $0\text{ V}$ (de la $+570\text{ mV}$ la $-608\text{ mV}$, diferența $1,2\text{ V}$).
  - **Durata de conducție a diodelor**: $t_1 = \mathbf{2\text{ ms}}$ (încărcare), iar descărcarea durează $8\text{ ms}$ (`T2 - T1 = 8.0 ms`).

### Rezultate `RB_PM_C1_R2` (Simulare vs Teorie)
| Mărime | Simulare (Multisim) | Teorie (Predicție) |
| :--- | :---: | :---: |
| Valoare de vârf **$U_{om}$** | **$15,5\text{ V}$** | $16,98\text{ V}$ *(fără cădere pe diode!)* |
| Ondulație v-v **$U_{o\sim vv}$** | **$1,2\text{ V}$** | $\frac{U_O}{2f C_1 R_2} = \mathbf{1,618\text{ V}}$ |
| Valoare medie **$U_O$** | **$14,943\text{ V}$** (XMM1 DC) / $14,9\text{ V}$ (XSC1) | $\frac{U_{sm}}{1+1,73r} = \mathbf{16,18\text{ V}}$ |
| Ondulație ef. **$U_{oef\sim}$** (XMM1 AC) | **$370,5\text{ mV}$** | — |
| Cădere pe o diodă **$U_{AKm}$** | **$0,735\text{ V}$** | — |
| Factor de ondulație **$r$** | **$0,024$** (XMM1) / $0,022$ (XSC1) | $\frac{1}{4\cdot 1,73 \cdot f C_1 R_2} = \mathbf{0,028}$ |

> [!important] De ce $U_{om}$ a scăzut la $15,5\text{ V}$ (față de $16,2\text{ V}$ la `RB_PM_R1`)?
> Pentru că aici diodele conduc doar un timp foarte scurt ($t_1 = 2\text{ ms}$), în care trebuie să furnizeze un **impuls mare de curent** pentru a reîncărca condensatorul $C_1$ și a alimenta sarcina grea $R_2 = 1\text{ k}\Omega$! Curentul de vârf mare prin diode face ca $U_{AKm}$ să urce până la **$0,735\text{ V}$** ($2 \times 0,735 \approx 1,47\text{ V}$ pierduți din $16,97\text{ V}$ $\Rightarrow 15,5\text{ V}$). De asemenea, formulele teoretice din PDF neglijează aceste $2U_{AKm}$, de aceea $U_O$ teoretic ($16,18\text{ V}$) este cu $\sim 1,2\text{ V}$ mai mare decât cel simulat ($14,94\text{ V}$)!

---

## Varianta d) `RB_PM_C2_R1` — Filtru mare + Sarcină mică

- **Configurație**: `K0 = 1`, `K2 = 1`, `K3 = 2` (**$C_2 = 1000\ \mu\text{F}$**), `K1 = 1` (**$R_1 = 10\text{ k}\Omega$**).
- **Constanta de timp**: $\tau = R_1 \cdot C_2 = 10\text{ k}\Omega \times 1000\ \mu\text{F} = \mathbf{10\text{ s}}$ (**de 100 de ori mai mare** decât la varianta `c`!).
- **Ce vedem pe [[Osciloscopul (XSC1)|osciloscop]]**:
  - Pe **DC** (`10 V/Div`, Fig. 6): o **linie practic dreaptă orizontală** la $\approx 15,7\text{ V}$! Ondulația nu se mai vede deloc pe scala de $10\text{ V/Div}$.
  - Pe **AC** (`5 mV/Div`, Fig. 7): mărind sensibilitatea de **2000 de ori** (de la $10\text{ V/Div}$ la $5\text{ mV/Div}$!), reapare forma de dinți de fierăstrău, dar minusculă: **$U_{o\sim vv} = 14\text{ mV}$** ($0,014\text{ V}$)!
  - **Durata de conducție a diodelor**: scade și mai mult, la **$t_1 = 1,6\text{ ms}$** (descărcare $8,4\text{ ms}$).

### Rezultate `RB_PM_C2_R1` (Simulare vs Teorie)
| Mărime | Simulare (Multisim) | Teorie (Predicție) |
| :--- | :---: | :---: |
| Valoare de vârf **$U_{om}$** | **$15,7\text{ V}$** | $16,968\text{ V}$ *(fără cădere pe diode)* |
| Ondulație v-v **$U_{o\sim vv}$** | **$14\text{ mV}$** ($0,014\text{ V}$) | $\frac{U_O}{2f C_2 R_1} = \mathbf{16,9\text{ mV}}$ |
| Valoare medie **$U_O$** | **$15,689\text{ V}$** (XMM1 DC) | $\frac{U_{sm}}{1+1,73r} = \mathbf{16,96\text{ V}}$ |
| Ondulație ef. **$U_{oef\sim}$** (XMM1 AC) | **$4,298\text{ mV}$** | — |
| Cădere pe o diodă **$U_{AKm}$** | **$0,635\text{ V}$** | — |
| Factor de ondulație **$r$** | **$0,00025$** (0,025%!) | $\frac{1}{4\cdot 1,73 \cdot f C_2 R_1} = \mathbf{0,000289}$ |

---

## Cum spui la oral
> „Introducerea filtrului capacitiv netezește spectaculos tensiunea: în loc să cadă la zero, condensatorul se încarcă rapid pe durata scurtă $t_1$ și se descarcă lent prin sarcină, dând o formă de undă în dinți de fierăstrău. La `C1 = 100 μF` cu sarcină grea `R2 = 1 kΩ`, $U_O$ urcă la $14,94\text{ V}$ și ondulația scade la $1,2\text{ V}$ ($r \approx 0,024$). Când mărim atât capacitatea la `C2 = 1000 μF` cât și rezistența la `R1 = 10 kΩ`, produsul $R \cdot C$ crește de 100 de ori: tensiunea pe DC arată ca o linie dreaptă la $15,7\text{ V}$, iar ondulația scade de aproape 100 de ori, la doar $14\text{ mV}$ ($r = 0,00025$), vizibilă doar pe cuplaj AC la `5 mV/Div`.”

---

## Pasul final pentru examenul oral
→ [[Lab 03 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- Cu cât a crescut constanta de timp $\tau = R \cdot C$ de la varianta `c` (`C1_R2`) la varianta `d` (`C2_R1`), și cum se reflectă asta în factorul de ondulație $r$?
> $C$ a crescut de $10\times$ ($100\ \mu\text{F} \to 1000\ \mu\text{F}$) și $R_L$ a crescut de $10\times$ ($1\text{ k}\Omega \to 10\text{ k}\Omega$), deci $\tau = R \cdot C$ a crescut de **$100\times$**! Ca urmare, factorul de ondulație $r$ a scăzut exact de **$\sim 100\times$** (de la $0,024$ la $0,00025$).

> [!question]- De ce valorile teoretice ale lui $U_O$ la variantele cu filtru ($16,18\text{ V}$ și $16,96\text{ V}$) sunt mai mari cu $\sim 1,2 - 1,3\text{ V}$ față de simulare ($14,94\text{ V}$ și $15,69\text{ V}$)?
> Pentru că formula teoretică $U_O = \frac{U_{sm}}{1 + 1,73r}$ folosește direct $U_{sm} = 16,97\text{ V}$ și **neglijează căderea de tensiune pe cele 2 diode reale aflate în serie** ($2 U_{AKm} \approx 1,3 - 1,47\text{ V}$).
