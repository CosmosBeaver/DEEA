---
tags:
  - baza-teoretica
  - semnale
---

# Curent Alternativ (AC) vs Curent Continuu (DC)

← Înapoi la [[00_Cuprins_DEEA]]

## De ce contează?
Aproape toate aparatele electronice (telefon, laptop, circuite integrate) au nevoie de **tensiune continuă (DC)** stabilă. În schimb, rețeaua electrică (priza) furnizează **tensiune alternativă (AC)**, deoarece se transportă mult mai ușor pe distanțe mari și se poate transforma ușor cu transformatoare.

Scopul unui [[Redresare si Puntea Redresoare (Graetz)|redresor]] este exact această conversie: **AC → DC**.

---

## 1. Curentul Continuu (DC — *Direct Current*, notat `c.c.` sau `—`)
- Sensul curentului și polaritatea tensiunii rămân **constante în timp** (de exemplu, $+12\text{ V}$ constant, ca la o baterie).
- Grafic: o linie dreaptă orizontală.

## 2. Curentul Alternativ (AC — *Alternating Current*, notat `c.a.` sau `~`)
- Tensiunea își schimbă periodic **valoarea și sensul** (polaritatea): o jumătate de perioadă este pozitivă (**semialternanța pozitivă**), iar cealaltă jumătate este negativă (**semialternanța negativă**).
- Forma standard (sinusoidală):
$$u(t) = U_m \cdot \sin(2\pi f t)$$

```text
  u(t)
   ^
+Um|    /\            /\       <- Semialternanta pozitiva (+)
   |   /  \          /  \
 0 +--+----+--------+----+---> t
   |       \  /          \  /
-Um|        \/            \/   <- Semialternanta negativa (-)
   |<--- T = 20 ms --->|
```

### Parametrii cheie ai unui semnal periodic
- **Perioada ($T$)**: timpul în care semnalul execută un ciclu complet (o alternanță pozitivă + una negativă). Se măsoară în secunde ($\text{s}$, $\text{ms}$).
- **Frecvența ($f$)**: câte cicluri complete au loc într-o secundă. Se măsoară în Herți ($\text{Hz}$):
$$f = \frac{1}{T}$$
- **În Lab 03**: sursa `V1` are $f = 50\text{ Hz}$, deci perioada semnalului de intrare este:
$$T = \frac{1}{50\text{ Hz}} = 0,02\text{ s} = 20\text{ ms}$$
(10 ms semialternanța pozitivă + 10 ms semialternanța negativă).

---

## Cum spui la oral
> „La intrarea circuitului avem o tensiune alternativă sinusoidală de $50\text{ Hz}$ (perioada $20\text{ ms}$), care își schimbă polaritatea de 50 de ori pe secundă. Noi vrem să o transformăm într-o tensiune continuă (unidirecțională și cât mai constantă), folosind o punte redresoare și un filtru capacitiv.”

---

## Legături utile
- Cum măsurăm amplitudinea și media unui semnal: [[Valori ale Semnalului (Varf, Efectiv, Mediu)]]
- Cum vedem semnalul în timp: [[Osciloscopul (XSC1)]]
- Cum transformăm AC în DC: [[Redresare si Puntea Redresoare (Graetz)]]

---

## Autoverificare

> [!question]- Dacă frecvența semnalului de la intrare este $f = 50\text{ Hz}$, cât durează o singură semialternanță (doar partea pozitivă)?
> Perioada completă este $T = 1/50 = 20\text{ ms}$. O semialternanță reprezintă jumătate de perioadă, deci durează **$10\text{ ms}$**.

> [!question]- De ce pe osciloscop tensiunea redresată din Lab 03 are perioada $T = 10\text{ ms}$ (frecvența $100\text{ Hz}$), dublă față de intrare?
> Pentru că [[Redresare si Puntea Redresoare (Graetz)|redresorul bialternanță]] „întoarce” semialternanța negativă în sus (pozitiv), astfel încât forma de undă se repetă la fiecare $10\text{ ms}$ în loc de $20\text{ ms}$.
