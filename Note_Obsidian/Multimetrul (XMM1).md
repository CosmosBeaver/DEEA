---
tags:
  - baza-teoretica
  - instrument
  - multisim
---

# Multimetrul (`XMM1`) — Conectare și Citire

← Înapoi la [[00_Cuprins_DEEA]]

În [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)|Lab 03]], multimetrul (`XMM1`) este folosit exclusiv ca **voltmetru** pentru a măsura valorile numerice precise ale componentei continue și ale componentei ondulatorii.

---

## 1. Principii de conectare
- Un voltmetru se conectează întotdeauna **în paralel** cu elementul/ieșirea pe care o măsoară (are rezistență internă foarte mare, deci practic nu trage curent din circuit).
- În Lab 03:
  - Borna **`+`** a lui `XMM1` → la ieșirea pozitivă a punții (pinul `2`).
  - Borna **`-`** a lui `XMM1` → la masa circuitului (GND) / borna `-` a punții (pinul `3`).

---

## 2. Cele două setări folosite în Lab 03

Multimetrul se setează pe **`V`** (Voltmetru), apoi se comută între cele două moduri de cuplaj:

| Buton Multimetru | Mod | Ce măsoară exact | Simbol în Lab 03 |
| :---: | :--- | :--- | :---: |
| **`—`** | **DC (c.c.)** | **Valoarea medie** a tensiunii de la ieșire (componenta continuă utilă) | **$U_O$** |
| **`~`** | **AC (c.a.)** | **Valoarea efectivă (RMS) doar a componentei ondulatorii** (blochează DC!) | **$U_{oef\sim}$** |

> [!tip] Legătura directă cu factorul de ondulație!
> Cele două citiri ale multimetrului îți dau **imediat** [[Factorul de Ondulatie si Randamentul|factorul de ondulație $r$]] printr-o simplă împărțire:
> $$r = \frac{U_{oef\sim}}{U_O} = \frac{\text{citirea pe AC (\textasciitilde)}}{\text{citirea pe DC (—)}}$$

---

## Cum spui la oral
> „Multimetrul se conectează în paralel cu ieșirea punții, setat ca voltmetru (`V`). Pe modul **DC (`—`)** citim valoarea medie $U_O$ a tensiunii redresate, iar pe modul **AC (`~`)** citim valoarea efectivă a componentei ondulatorii $U_{oef\sim}$. Raportul lor, $U_{oef\sim} / U_O$, ne dă direct factorul de ondulație $r$.”

---

## Legături utile
- Semnificația lui $U_O$ și $U_{oef\sim}$: [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]
- Cum se compară cu măsurarea grafică: [[Osciloscopul (XSC1)]]
- Formula factorului de ondulație: [[Factorul de Ondulatie si Randamentul]]

---

## Autoverificare

> [!question]- Ce ar trebui să observi la citirea multimetrului pe AC (`~`) pe măsură ce treci de la redresor fără filtru, la filtru cu `C1 = 100 μF`, apoi la `C2 = 1000 μF`?
> Citirea pe AC ($U_{oef\sim}$) **scade drastic**: de la $\approx 5,22\text{ V}$ (fără filtru) → la $370,5\text{ mV}$ (`C1_R2`) → până la doar $4,3\text{ mV}$ (`C2_R1`), semn că ondulațiile au fost aproape complet eliminate!
