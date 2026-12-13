---
tags:
  - lab03
  - variante
---

# Lab 03a — Redresor fără Filtru (În Gol și În Sarcină)

← Înapoi la [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]] | [[00_Cuprins_DEEA]]

În primele două variante (`a` și `b`), **nu avem condensator de filtrare** (`K2 = 0`). Vedem direct forma de undă pulsatorie produsă de [[Redresare si Puntea Redresoare (Graetz)|puntea redresoare]] și observăm efectul conectării unei [[Rezistorul si Rezistenta de Sarcina|rezistențe de sarcină]].

---

## Setări comune ale [[Osciloscopul (XSC1)|osciloscopului]]
- **Timebase**: `5 ms/Div` (o perioadă redresată $T = 10\text{ ms}$ ocupă 2 diviziuni).
- **Channel A**: `10 V/Div`.
- **Pe cuplaj `DC`**: vedem arcele pozitive plecând din $0\text{ V}$ până la $U_{om}$ (Fig. 2).
- **Pe cuplaj `AC`**: aceleași arce, dar mutate în jos astfel încât valoarea medie $U_O$ devine axa $0\text{ V}$ (Fig. 3) — se vede clar $U_{o\sim vv} = U_{om}$!

---

## Varianta a) `RB_PM_OO` — În gol (`K0 = 0`)

- **Configurație**: nici sarcina, nici filtrul nu sunt conectate. La ieșire sunt doar osciloscopul și multimetrul (rezistență internă extrem de mare $\Rightarrow$ curent aproape zero).
- **Forma de undă**: arce de sinusoidă pozitive care coboară până la $0\text{ V}$ la fiecare $10\text{ ms}$ ($f = 100\text{ Hz}$).

### Rezultate (Simulare vs Teorie)
| Mărime | Simulare (Multisim) | Teorie (Predicție) | Observații |
| :--- | :---: | :---: | :--- |
| Valoare de vârf **$U_{om}$** | **$16,8\text{ V}$** | $\approx 16,97\text{ V}$ (ideal) | Foarte aproape de $U_{sm} = 16,97\text{ V}$! |
| Ondulație v-v **$U_{o\sim vv}$** | **$16,8\text{ V}$** | $16,8\text{ V}$ | Egală cu $U_{om}$ (coboară până la $0\text{ V}$) |
| Perioada / Frecvența | **$10\text{ ms}$ / $100\text{ Hz}$** | $10\text{ ms}$ / $100\text{ Hz}$ | Dublul frecvenței de intrare ($50\text{ Hz}$) |
| Valoare medie **$U_O$** (XMM1 DC) | **$10,647\text{ V}$** | $2U_{sm}/\pi = \mathbf{10,81\text{ V}}$ | Mică diferență datorată diodelor reale |
| Ondulație ef. **$U_{oef\sim}$** (XMM1 AC) | **$5,221\text{ V}$** | — | Ondulație uriașă! |
| Cădere pe o diodă **$U_{AKm}$** | **$0,085\text{ V}$** | $(16,97 - 16,8)/2 = 0,085\text{ V}$ | Foarte mică pentru că curentul e aproape 0! |
| Factor de ondulație **$r$** | **$0,49$** ($U_{oef\sim}/U_O$) | $\sqrt{(U_{oef}/U_O)^2-1} = \mathbf{0,46}$ | Aproape 50% ondulație (nefiltrat) |

---

## Varianta b) `RB_PM_R1` — În sarcină, fără filtru ($R_1 = 10\text{ k}\Omega$)

- **Configurație**: `K0 = 1` (închis), `K2 = 0` (fără filtru), `K1 = 1` ($R_1 = 10\text{ k}\Omega$).
- **Ce se schimbă fizic?** Acum prin circuit (și prin cele **2 diode** aflate în conducție) trece un curent de sarcină nenul ($I_{om} = 1,62\text{ mA}$, $I_O = 1,02\text{ mA}$).
- Din cauza curentului, pe [[Dioda Semiconductoare|diodele reale]] (care au rezistență dinamică $r_d \approx 200 - 238\ \Omega$) apare o cădere de tensiune mult mai mare decât în gol: $U_{AKm}$ crește de la $0,085\text{ V}$ la **$0,385\text{ V}$**!

### Rezultate (Simulare vs Teorie cu $r_d \approx 200\ \Omega$)
| Mărime | Simulare (Multisim) | Teorie (Predicție) |
| :--- | :---: | :---: |
| Valoare de vârf **$U_{om}$** | **$16,2\text{ V}$** | $U_{sm}\frac{R_1}{R_1+2r_d} = \mathbf{16,32\text{ V}}$ |
| Valoare medie **$U_O$** (XMM1 DC) | **$10,189\text{ V}$** | $\frac{2U_{sm}R_1}{\pi(R_1+2r_d)} = \mathbf{10,39\text{ V}}$ |
| Ondulație ef. **$U_{oef\sim}$** (XMM1 AC) | **$5,082\text{ V}$** | — |
| Cădere pe o diodă **$U_{AKm}$** | **$0,385\text{ V}$** | $0,325\text{ V}$ |
| Curent de vârf **$I_{om}$** / mediu **$I_O$** | $1,62\text{ mA}$ / $1,02\text{ mA}$ | $1,62\text{ mA}$ / $1,02\text{ mA}$ |
| Rezistență dinamică **$r_d = U_{AKm}/I_{om}$** | **$237,6\ \Omega$** | $\approx 200\ \Omega$ (catalog) |
| Factor de ondulație **$r$** | **$0,498$** | **$0,489$** |
| Randament **$\eta$** | **$0,76$ (76%)** | **$0,76$ (76%)** |

---

## Comparație scurtă: În gol vs În sarcină (fără filtru)
- **Forma de undă**: identică (arce pozitive la $100\text{ Hz}$ care coboară la $0\text{ V}$).
- **Factorul de ondulație $r$**: rămâne practic neschimbat ($\approx 0,49 - 0,50$), pentru că nu există filtru!
- **Tensiunea de ieșire ($U_{om}$ și $U_O$)**: **scade ușor în sarcină** ($U_{om}: 16,8\text{ V} \to 16,2\text{ V}$; $U_O: 10,65\text{ V} \to 10,19\text{ V}$) deoarece curentul prin sarcină produce o cădere de tensiune mai mare pe cele două diode aflate în conducție ($2 U_{AKm}$ crește de la $0,17\text{ V}$ la $0,77\text{ V}$).

---

## Cum spui la oral
> „Fără filtru capacitiv, la ieșire obținem o tensiune pulsatorie formată din arce pozitive cu frecvența dublă ($100\text{ Hz}$, $T = 10\text{ ms}$) și un factor de ondulație foarte mare ($r \approx 0,49$). Când conectăm rezistența de sarcină $R_1 = 10\text{ k}\Omega$, forma de undă și factorul de ondulație nu se îmbunătățesc, dar tensiunea de ieșire scade ușor (de la $16,8\text{ V}$ la $16,2\text{ V}$ la vârf) deoarece curentul de sarcină determină o cădere de tensiune mai mare pe cele două diode reale ale punții.”

---

## Continuă cu variantele cu filtru
→ [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]]

---

## Autoverificare

> [!question]- De ce în gol ($RB\_PM\_OO$) căderea pe o diodă este doar $0,085\text{ V}$, iar în sarcină ($RB\_PM\_R1$) crește la $0,385\text{ V}$?
> Caracteristica $I-U$ a [[Dioda Semiconductoare|diodei]] este exponențială: la curent aproape zero (în gol), tensiunea necesară e foarte mică; când sarcina $R_1$ absoarbe $1,62\text{ mA}$, punctul de funcționare urcă pe caracteristica diodei, crescând $U_{AKm}$.

> [!question]- Cum se explică diferența mică dintre $U_O$ simulat ($10,189\text{ V}$) și $U_O$ teoretic ($10,39\text{ V}$) la `RB_PM_R1`?
> În calculul teoretic s-a aproximat rezistența dinamică cu $r_d \approx 200\ \Omega$ și s-a neglijat tensiunea de prag neliniară a diodei reale din modelul SPICE al `1B4B42` (în simulare, $r_d$ efectiv a ieșit $237,6\ \Omega$).
