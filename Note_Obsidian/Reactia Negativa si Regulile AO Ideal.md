---
tags:
  - baza-teoretica
  - ao
---

# Reacția Negativă și cele 2 Reguli ale AO Ideal

← Înapoi la [[00_Cuprins_DEEA]]

## De ce NU folosim AO în „buclă deschisă” ca amplificator?
În **buclă deschisă** (fără legătură între ieșire și intrare), [[Amplificatorul Operational (AO 741)|AO 741]] are un câștig enorm ($A_{U0} \approx 100.000$). Chiar și o intrare minusculă de $0,2\text{ mV}$ ar cere $0,2\text{ mV} \times 100.000 = 20\text{ V}$, deci AO ar sări imediat în **saturație** ($\pm 11,1\text{ V}$)! În plus, $A_{U0}$ variază cu temperatura și de la un cip la altul.

## Soluția: Reacția Negativă (*Negative Feedback* — Buclă închisă)
Conectăm un rezistor (**`R4 = 20 kΩ`** în schema ta!) între **ieșirea AO (pin `6`)** și **intrarea inversoare (`-`, pin `2`)**.

**Intuiție (termostatul de cameră)**:
- Când ieșirea tinde să crească prea mult, `R4` trimite o fracțiune din ieșire înapoi la intrarea **`-`** (care *scade* ieșirea), frânând automat creșterea!
- Rezultat: AO se **autostabilizează** într-un echilibru precis, în care amplificarea totală (în buclă închisă, $A_{UR0}$) **nu mai depinde de câștigul intern $A_{U0}$ al lui `741`**, ci **exclusiv de raportul rezistoarelor externe (`R4` și `R5`)**!

> [!tip] Comparație rapidă cu Lab 05 (ca să nu le confunzi la examen!)
> - **Lab 04 (Amplificator liniar)**: reacția merge la borna **`-` (inversoare)** $\Rightarrow$ **reacție negativă** $\Rightarrow$ stabilizare, amplificare liniară!
> - **Lab 05 (Comparator cu histerezis)**: reacția merge la borna **`+` (neinversoare)** $\Rightarrow$ **reacție pozitivă** $\Rightarrow$ basculare bruscă între saturații ($\pm U_{Osat}$)!

---

## Cele 2 „Reguli de Aur” ale AO Ideal (cu Reacție Negativă)

Cu aceste 2 reguli poți **deduce pe loc la tablă/oral** formulele ambelor amplificatoare, fără să le tocești!

### Regula 1: Curenții de intrare sunt ZERO ($I_+ = I_- = 0$)
- Intrările `+` și `-` ale unui AO ideal au **rezistență de intrare infinită** ($R_i \to \infty$).
- Asta înseamnă că **nu intră curent în pinii `2` și `3` ai lui `741`**! Tot curentul care vine prin `R5` este obligat să treacă mai departe prin `R4`!

### Regula 2: „Scurtcircuitul virtual” ($v_- \approx v_+$)
- Deoarece $u_o = A_{U0} \cdot (v_+ - v_-)$ și $A_{U0}$ este uriaș ($\to \infty$), pentru ca ieșirea $u_o$ să rămână finită (nesaturată, între $-11\text{ V}$ și $+11\text{ V}$), diferența dintre intrări trebuie să fie practic ZERO:
$$v_+ - v_- = \frac{u_o}{A_{U0}} \approx 0 \quad \Longrightarrow \quad \mathbf{v_- \approx v_+}$$
- **De ce „virtual”?** Pinii `2` și `3` **nu** sunt legați cu sârmă între ei (nu trece curent între ei, conform Regulii 1!), dar reacția negativă ajustează ieșirea astfel încât potențialul pinului `2` să copieze mereu potențialul pinului `3`!
- **Caz special (Inversor)**: când pinul `3` (`+`) e legat la masă ($v_+ = 0\text{ V}$), atunci și pinul `2` (`-`) stă la $v_- \approx 0\text{ V}$ — acesta se numește **masă virtuală** (*virtual ground*)!

---

## Cum spui la oral
> „Prin conectarea rezistorului `R4` între ieșire și borna inversoare (`-`), închidem AO într-o **buclă de reacție negativă**. Aceasta scade câștigul enorm și imprecis al AO într-un câștig stabil și precis, determinat doar de raportul rezistoarelor `R4` și `R5`. În regim liniar cu reacție negativă, AO ideal respectă două reguli: nu absoarbe curent pe intrări ($I_+ = I_- = 0$) și menține cele două intrări la același potențial ($v_- \approx v_+$ — scurtcircuit virtual).”

---

## Legături utile
- Cum aplicăm cele 2 reguli ca să obținem $-2$: [[Lab 04a - Amplificatorul Inversor]]
- Cum aplicăm cele 2 reguli ca să obținem $+3$: [[Lab 04b - Amplificatorul Neinversor]]
- Când NU mai e ideal (offset, saturație, frecvență): [[Parametri Reali ai AO (Offset, Saturatie, Banda de Trecere)]]

---

## Autoverificare

> [!question]- De ce spunem că reacția din Lab 04 este „negativă” chiar și atunci când configurăm circuitul ca Amplificator Neinversor?
> Pentru că **firul de reacție (`R4 = 20 kΩ`) rămâne conectat tot la intrarea inversoare (`-`, pin `2`)**! „Inversor” vs „Neinversor” se referă la **unde aplicăm semnalul de intrare**, nu la reacție — ambele montaje din Lab 04 au **reacție negativă**!

> [!question]- Ce se întâmplă cu regula $v_- \approx v_+$ dacă semnalul de intrare e prea mare și AO intră în saturație?
> Regula **încetează să mai fie valabilă!** Când ieșirea se blochează la $\pm 11,1\text{ V}$, bucla de reacție nu mai poate compensa creșterea intrării, deci $v_-$ și $v_+$ devin diferite.
