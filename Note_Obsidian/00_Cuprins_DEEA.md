---
tags:
  - cuprins
  - deea
  - examen
---

# Cuprins — Laborator DEEA (Pregătire Examen Oral)

Acesta este punctul central al notițelor pentru **testul practic-oral de laborator la DEEA**. La examen se extrage **o singură schemă din cele 3 laboratoare** (realizată în Multisim) și trebuie să demonstrezi conectarea componentelor/instrumentelor, să vizualizezi formele de undă și să explici funcționarea.

> [!tip] Cum să folosești acest vault în Obsidian
> - Deschide folderul `Note_Obsidian` ca Vault în Obsidian (sau folderul `DEEA`).
> - Parcurge notițele **în ordinea de mai jos**, dând click pe `[[wiki-linkuri]]` ori de câte ori întâlnești un termen neclar.
> - La finalul fiecărei notițe ai o secțiune **„Cum spui la oral”** și **întrebări de autoverificare** (dă click pe ele ca să vezi răspunsul).

---

## 1. Baza teoretică (Recapitulare)

### Noțiuni de semnale
1. [[Curent Alternativ vs Curent Continuu]] — de ce avem nevoie să transformăm semnalul de la priză
2. [[Valori ale Semnalului (Varf, Efectiv, Mediu)]] — ce înseamnă $U_m$, $U_{ef}$, $U_O$ și $U_{o\sim vv}$

### Componente electronice
3. [[Dioda Semiconductoare]] — supapa unisens, tensiunea de prag și rezistența dinamică $r_d$
4. [[Rezistorul si Rezistenta de Sarcina]] — ce înseamnă „în gol” vs „în sarcină”
5. [[Condensatorul si Filtrul Capacitiv]] — cum „netezește” condensatorul tensiunea
6. [[Amplificatorul Operational (AO 741)]] — pini, alimentare simetrică $\pm 12\text{ V}$ și saturație

### Instrumente de măsură în Multisim
7. [[Osciloscopul (XSC1)]] — baze de timp, scale, cursoare, cuplaj DC/AC și **modul pe 2 canale (A & B)**
8. [[Multimetrul (XMM1)]] — măsurarea valorii medii (DC) vs ondulației efective (AC)
9. [[Generatorul de Functii (XFG1)]] — generarea semnalului sinusoidal/triunghiular de test

### Teoria redresării (Lab 03)
10. [[Redresare si Puntea Redresoare (Graetz)]] — cum funcționează cele 4 diode din punte
11. [[Factorul de Ondulatie si Randamentul]] — cum măsurăm „calitatea” tensiunii redresate

### Teoria amplificatoarelor cu AO (Lab 04)
12. [[Reactia Negativa si Regulile AO Ideal]] — buclă închisă, $I_+ = I_- = 0$ și scurtcircuitul virtual ($V_+ \approx V_-$)
13. [[Parametri Reali ai AO (Offset, Saturatie, Banda de Trecere)]] — rolul lui `R1/R2 = 6,8 kΩ`, `V1` (DC Sweep) și `AC Analysis`

---

## 2. Subiecte de Examen (conform `Test_DEEA_Lab.pdf`)

### Subiectul 1: Redresor bialternanță în punte (Lab 03) — *Disponibil*
- [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]] — schema, conectare în Multisim, comutatoare
- [[Lab 03a - Redresor Fara Filtru (In Gol si In Sarcina)]] — variantele `RB_PM_OO` și `RB_PM_R1`
- [[Lab 03b - Redresor cu Filtru Capacitiv (C1_R2 si C2_R1)]] — variantele `RB_PM_C1_R2` și `RB_PM_C2_R1`
- [[Lab 03 - Comparatie si Pregatire Examen Oral]] — tabel comparativ, discurs de 2 minute și întrebări de examen

### Subiectul 2: Amplificator inversor și neinversor cu AO (Lab 04) — *Disponibil*
- [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]] — schema ta de laborator (`Schema_Lab04.png`), rolul fiecărei piese, comutarea cu `Space`
- [[Lab 04a - Amplificatorul Inversor]] — amplificare $A_{UR0} = -2$, defazaj $180^\circ$, forme de undă
- [[Lab 04b - Amplificatorul Neinversor]] — amplificare $A_{UR0} = +3$, sinfazat ($0^\circ$), forme de undă
- [[Lab 04 - Comparatie si Pregatire Examen Oral]] — tabel comparativ, checklist de examen, discurs de 2 minute și întrebări de oral

### Subiectul 3: Comparator de tensiune cu histerezis - inversor (Lab 05) — *Urmează*
- *Se va adăuga după Lab 04.*
