---
tags:
  - baza-teoretica
  - redresare
---

# Redresarea și Puntea Redresoare (Puntea Graetz)

← Înapoi la [[00_Cuprins_DEEA]]

## Ce este redresarea?
**Redresarea** este procesul prin care transformăm o [[Curent Alternativ vs Curent Continuu|tensiune alternativă (AC)]] într-o tensiune **unidirecțională** (care are mereu același semn, de ex. doar pozitivă).

- **Redresor monoalternanță** (1 diodă): lasă să treacă doar semialternanța pozitivă și o taie pe cea negativă (pierde jumătate din semnal, greu de filtrat).
- **Redresor bialternanță în punte / Graetz** (4 [[Dioda Semiconductoare|diode]], în Lab 03 integratul `PM 1B4B42`): folosește **ambele** semialternanțe! O lasă pe cea pozitivă să treacă normal, iar pe cea negativă o **inversează** astfel încât curentul prin sarcină să curgă mereu în **același sens**!

---

## Cum funcționează puntea cu 4 diode (`PM 1B4B42`)

```text
                       (+) Ieșire DC (Pin 2) -> spre Sarcina R_L / Filtru C
                              ^
                         D1 /   \ D2
                           /     \
  AC Intrare (Pin 4) o----+       +----o AC Intrare (Pin 1)
      (de la V1 +)         \     /        (de la V1 -)
                         D4 \   / D3
                              v
                       (-) Ieșire DC (Pin 3) -> la Masă (GND)
```
*(Săgețile tuturor celor 4 diode din punte sunt orientate de jos în sus: dinspre pinul `3` spre pinii AC `4`/`1`, și dinspre pinii AC `4`/`1` spre pinul `2`!)*

### 1. Semialternanța pozitivă ($0 \dots 10\text{ ms}$): Pin `4` este `+`, Pin `1` este `-`
- Curentul pleacă din Pin `4` (`+`) → trece prin **D1** (polarizată direct) → iese prin **Pin `2` (`+`)** → trece prin sarcină ($R_L$) de sus în jos → ajunge la **Masă / Pin `3` (`-`)** → trece prin **D3** (polarizată direct) → se întoarce în Pin `1` (`-`).
- În acest timp, **D2 și D4 sunt blocate** (polarizate invers).

### 2. Semialternanța negativă ($10 \dots 20\text{ ms}$): Pin `1` este `+`, Pin `4` este `-`
- Curentul pleacă din Pin `1` (`+`) → trece prin **D2** (polarizată direct) → iese tot prin **Pin `2` (`+`)** → trece prin sarcină ($R_L$) **în același sens** (de sus în jos!) → ajunge la **Masă / Pin `3` (`-`)** → trece prin **D4** (polarizată direct) → se întoarce în Pin `4` (`-`).
- În acest timp, **D1 și D3 sunt blocate**.

---

## 3 consecințe esențiale ale punții bialternanță

1. **Tensiunea la ieșire are forma de „arce” pozitive** (modulul sinusoidei, $|u(t)|$, fără filtru):
```text
  Intrare AC (50 Hz, T=20ms):      Ieșire redresată fără filtru (100 Hz, T=10ms):
      /\        /\                     /\    /\    /\    /\
  ---+  \  /\  /  \---             ---/  \--/  \--/  \--/  \---
         \/  \/                       0  10  20  30  40 ms
```
2. **Frecvența se dublează**: de la $f = 50\text{ Hz}$ ($T = 20\text{ ms}$) la **$f_{redresat} = 2f = 100\text{ Hz}$ ($T = 10\text{ ms}$)**!
3. **Conduc 2 diode în serie pe fiecare semialternanță**: de aceea la ieșire pierdem $2 \cdot U_{AKm}$ din valoarea de vârf:
$$U_{om} = U_{sm} - 2 \cdot U_{AKm}$$

---

## Cum spui la oral
> „Puntea redresoare `1B4B42` conține 4 diode conectate în punte Graetz. Pe semialternanța pozitivă conduc două diode diagonal opuse, iar pe semialternanța negativă conduc celelalte două, dirijând curentul prin sarcină **mereu în același sens**. Astfel obținem la ieșire o tensiune unidirecțională cu frecvență dublă ($100\text{ Hz}$, perioadă $10\text{ ms}$), iar valoarea de vârf este mai mică decât cea de intrare cu dublul căderii de tensiune pe o diodă ($2 U_{AKm}$).”

---

## Legături utile
- Principiul diodei: [[Dioda Semiconductoare]]
- Cum netezim aceste „arce” în DC curat: [[Condensatorul si Filtrul Capacitiv]]
- Cum conectăm puntea în Multisim fără scurtcircuit: [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)]]

---

## Autoverificare

> [!question]- Câte diode din puntea `1B4B42` conduc simultan la un moment dat?
> **Două diode** (conectate în serie cu sarcina): perechea D1–D3 pe o semialternanță și perechea D2–D4 pe cealaltă semialternanță.

> [!question]- Ce valoare medie teoretică ($U_O$) are un redresor bialternanță ideal fără filtru?
> $U_O = \frac{2 \cdot U_{sm}}{\pi} \approx 0,637 \cdot U_{sm}$. Pentru $U_{sm} = 16,97\text{ V}$, rezultă $U_O \approx 10,81\text{ V}$.
