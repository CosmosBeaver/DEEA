---
tags:
  - baza-teoretica
  - componenta
  - ao
---

# Amplificatorul Operațional (`AO 741`)

← Înapoi la [[00_Cuprins_DEEA]]

## Ce este un Amplificator Operațional (AO)?
Un **Amplificator Operațional** (în engleză *Op-Amp*) este un circuit integrat (un cip cu zeci de tranzistoare în interior) care funcționează ca un **amplificator diferențial de tensiune cu câștig uriaș**:

$$u_o = A_{U0} \cdot (v_+ - v_-)$$

- El ia **diferența** dintre tensiunea de la intrarea neinversoare ($v_+$, pin `3`) și tensiunea de la intrarea inversoare ($v_-$, pin `2`), și o înmulțește cu un factor enorm ($A_{U0} \approx 100.000 - 200.000$ la `741` în buclă deschisă!).
- De ce se numește „operațional”? Pentru că adăugând câteva rezistoare/condensatoare exterioare în [[Reactia Negativa si Regulile AO Ideal|buclă de reacție]], poate face operații matematice pe semnale: amplificare, inversare de semn, însumare, integrare, comparare etc.

---

## Pinii integratului `741` 

```text
                      V- (-12V, de la V2)
                          |  Pin 4
                          |
   Pin 2 (-)  -----------|\
   Intr. inversoare      | \
                         |  \______ Pin 6 (Ieșire u_o)
   Pin 3 (+)  -----------|  /
   Intr. neinversoare    | /
                         |/
                        / | \
                   Pin 7  |  Pin 1, 5 (BAL1, BAL2 - offset null, neconectați)
               V+ (+12V, de la V3)
```

|   Pin    |  Simbol  | Rol în circuit                                                         | Cum e conectat în schema ta (`Schema_Lab04.png`)               |
| :------: | :------: | :--------------------------------------------------------------------- | :------------------------------------------------------------- |
|  **2**   | **`-`**  | **Intrarea inversoare** (semnalul aplicat aici iese inversat ca semn)  | La nodul `2` (între `R5 = 10 kΩ` și reacția `R4 = 20 kΩ`)      |
|  **3**   | **`+`**  | **Intrarea neinversoare** (semnalul aplicat aici își păstrează semnul) | La nodul `3` (prin `S2` la `R1` sau `R2 = 6,8 kΩ`)             |
|  **6**   | **OUT**  | **Ieșirea** amplificatorului                                           | La nodul `7` (sarcina `R3`, reacția `R4`, `XSC1` Ch B, `XMM1`) |
|  **7**   | **`V+`** | **Alimentare pozitivă** ($+V_{CC}$)                                    | La **`+`** de la `V3 = 12V` (**$+12\text{ V}$**)               |
|  **4**   | **`V-`** | **Alimentare negativă** ($-V_{EE}$)                                    | La **`-`** de la `V2 = 12V` (**$-12\text{ V}$**)               |
| **1, 5** |  `BAL`   | Reglaj manual de offset (*Offset Null*)                                | Neconectați                                                    |

> [!warning] Atenție la orientarea pinilor `4` și `7` în screenshot-ul tău!
> În simbolul din Multisim din schema ta, intrarea `-` (pin `2`) este **sus**, iar `+` (pin `3`) este **jos** — prin urmare **`V-` (pin `4`) este SUS** și **`V+` (pin `7`) este JOS**! Verifică mereu polaritatea bateriilor: la pin `4` merge borna scurtă (`-`) a lui `V2` ($-12\text{ V}$), iar la pin `7` merge borna lungă (`+`) a lui `V3` ($+12\text{ V}$)!

---

## De ce avem nevoie de alimentare simetrică ($\pm 12\text{ V}$)?

Un amplificator **nu creează energie din nimic** — el „sculptează” tensiunea de la sursele de alimentare pentru a produce semnalul de ieșire.
- Dacă vrem ca ieșirea să poată da **atât tensiuni pozitive, cât și negative** (de ex. o sinusoidă centrată pe $0\text{ V}$!), AO trebuie alimentat simetric cu **$+12\text{ V}$** și **$-12\text{ V}$** față de masă (GND).
- **Limita de saturație**: ieșirea **nu poate depăși niciodată** tensiunile de alimentare! La `741` alimentat cu $\pm 12\text{ V}$, tranzistoarele interne „fură” cam $\sim 0,9 - 1\text{ V}$ la fiecare capăt, deci ieșirea se plafonează (intră în **saturație**) la:
$$U_{Osat} \approx \pm 11,1\text{ V}$$

---

## Cum spui la oral
> „Amplificatorul operațional `741` este un amplificator diferențial cu un câștig foarte mare în buclă deschisă, alimentat simetric cu $+12\text{ V}$ (pin `7`) și $-12\text{ V}$ (pin `4`) pentru a permite semnalului de ieșire să varieze atât pozitiv, cât și negativ față de masă, până la nivelurile de saturație de aproximativ $\pm 11,1\text{ V}$. Folosit cu reacție negativă prin rezistoare exterioare, obținem un amplificator liniar precis și stabil.”

---

## Legături utile
- Cum „îmblânzim” câștigul uriaș al AO: [[Reactia Negativa si Regulile AO Ideal]]
- Limitările reale ale lui `741`: [[Parametri Reali ai AO (Offset, Saturatie, Banda de Trecere)]]
- Schema ta completă de laborator: [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]]

---

## Autoverificare

> [!question]- Ce s-ar întâmpla cu o sinusoidă de ieșire centrată pe $0\text{ V}$ dacă am lega pinul `4` (`V-`) la masă ($0\text{ V}$) în loc de $-12\text{ V}$?
> Semnalul de ieșire nu ar mai putea coborî sub $0\text{ V}$ — toată semialternanța negativă ar fi tăiată (limitată spre $0\text{ V}$)! De aceea avem nevoie de alimentare simetrică ($\pm 12\text{ V}$).

> [!question]- Dacă `741` este alimentat la $\pm 12\text{ V}$, putem obține la ieșire o tensiune de $+15\text{ V}$?
> **Nu!** Ieșirea unui AO nu poate depăși tensiunea de alimentare — ba chiar se saturează cu $\approx 1\text{ V}$ sub alimentare, la **$U_{Osat} \approx \pm 11,1\text{ V}$**.
