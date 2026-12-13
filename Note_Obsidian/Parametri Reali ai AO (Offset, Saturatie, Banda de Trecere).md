---
tags:
  - baza-teoretica
  - ao
  - lab04
---

# Parametri Reali ai AO (Offset, Saturație, Bandă de Trecere)

← Înapoi la [[00_Cuprins_DEEA]] | [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]]

Un [[Amplificatorul Operational (AO 741)|AO 741]] real are 3 limitări importante, studiate exact în `Lab.04_Amplificatoare cu AO.pdf` — și ele explică **de ce există `R1 = 6,8 kΩ`, `R2 = 6,8 kΩ` și `V1 = 12V`** în schema ta!

---

## 1. Tensiunea de Offset ($U_{O,OS}$) și rolul rezistoarelor `R1 = R2 = 6,8 kΩ`

- **Problema reală**: dacă punem intrarea unui amplificator cu AO la $0\text{ V}$, la ieșire ar trebui să avem exact $0\text{ V}$. În realitate, din cauza imperfecțiunilor interne ale tranzistoarelor din `741` (tensiunea de offset la intrare $U_{OS}$ și curenții mici de polarizare $I_B \approx 500\text{ nA}$ care intră în pinii `2` și `3`), la ieșire apare o mică tensiune continuă de eroare numită **tensiune de offset la ieșire ($U_{O,OS}$)** (câțiva milivolți).
- **De ce sunt puse `R1 = 6,8 kΩ` și `R2 = 6,8 kΩ` în schema ta?**
  - Curentul de polarizare $I_B$ care trece prin rezistențele conectate la pinul `2` (`-`) produce o cădere de tensiune pe rezistența echivalentă văzută din pinul `2`:
$$R_{ech,-} = R_5 \parallel R_4 = \frac{10\text{ k}\Omega \times 20\text{ k}\Omega}{10\text{ k}\Omega + 20\text{ k}\Omega} = 6,67\text{ k}\Omega \approx \mathbf{6,8\text{ k}\Omega}$$
  - Dacă punem o rezistență egală (**$6,8\text{ k}\Omega$**) și pe intrarea neinversoare (`+`, pin `3`) — adică **`R1`** la inversor și **`R2`** la neinversor — cele două căderi de tensiune $I_B \cdot R_{ech}$ devin **egale pe ambele intrări** și, cum AO amplifică *diferența* $(v_+ - v_-)$, **efectul curentului de polarizare $I_B$ se anulează!**
  - **Rezultat din Lab 04**: fără `R1` (pin `+` direct la masă), $U_{O,OS} = 4,54\text{ mV}$; cu `R1 = 6,8 kΩ`, $U_{O,OS}$ **scade la $3,39\text{ mV}$**!
  - **Bonus**: rezistența de sarcină `R3` ($5,6\text{ k}\Omega$) **NU afectează** tensiunea de offset la ieșire (s-a verificat în PDF comutând la $1,5\text{ k}\Omega$).

---

## 2. Saturația și Caracteristica Statică de Transfer (`DC Sweep` cu `V1`)

- **Ce este?** Graficul tensiunii de ieșire $u_o$ în funcție de tensiunea continuă de intrare $u_i$ — obținut în Multisim prin **DC Sweep Analysis**, baleind sursa **`V1`** din schema ta între **$-7\text{ V}$ și $+7\text{ V}$** (cu pas $0,5\text{ V}$).
- **De ce e utilă?** Arată dintr-o privire:
  1. **Zona liniară** (linia dreaptă înclinată din mijloc): panta ei este exact amplificarea $A_{UR0}$ (`-2` la inversor, `+3` la neinversor).
  2. **Nivelurile de saturație ($U_{Osat}$)**: plafonarea orizontală la **$\pm 11,12\text{ V}$** (sub alimentarea de $\pm 12\text{ V}$).
  3. **Domeniul maxim de intrare fără distorsiuni ($U_{im,max}$)**:
     - Pentru ieșire nedistorsionată de max $U_{om,max} = 10\text{ V}$:
       - La **Inversor** ($|A|=2$): intrarea poate merge până la **$U_{im,max} = \pm 5\text{ V}$**.
       - La **Neinversor** ($A=3$): intrarea poate merge doar până la **$U_{im,max} \approx \pm 3,3\text{ V}$**! (Dacă depășești acest prag, vârfurile sinusoidei se „taie” / aplatizează la $\pm 11,1\text{ V}$!).

```text
   Inversor (panta = -2)                  Neinversor (panta = +3)
        u_o                                    u_o
   +11.1|___                              +11.1|         _____
        |   \                                  |        /
     0 -+----\----+---> u_i                 0 -+-------/------+---> u_i
        |-5   \ +5                             |  -3.3/ +3.3
   -11.1|      \___                       -11.1|_____/
```

---

## 3. Răspunsul în Frecvență și Banda de Trecere ($f_{sr}$ — `AC Analysis`)

- Un AO real **nu poate amplifica la fel de bine la frecvențe foarte înalte**. Pentru `741`, **frecvența de tranziție** (unde câștigul scade la 1) este **$f_t = 1\text{ MHz}$**.
- **Regula produsului Câștig × Bandă**: cu cât cerem o amplificare mai mare, cu atât **banda de trecere $f_{sr}$** (frecvența la care câștigul scade cu $3\text{ dB}$) devine mai îngustă:
$$f_{sr} \approx \frac{f_t}{|A_{UR0}|}$$
  - **Inversor**: simulat $f_{sr} = \mathbf{316\text{ kHz}}$ (câștig în bandă $G_{UR0} = 20\log 2 = 6,02\text{ dB}$; teoretic simplu din PDF $1\text{ MHz}/2 = 500\text{ kHz}$).
  - **Neinversor**: simulat $f_{sr} = \mathbf{330\text{ kHz}}$ (câștig în bandă $G_{UR0} = 20\log 3 = 9,54\text{ dB}$; teoretic $1\text{ MHz}/3 = 333\text{ kHz}$).
- Peste frecvența $f_{sr}$, câștigul scade cu panta caracteristică de **$-20\text{ dB/decadă}$** (specifică AO compensate intern cu pol dominant).

---

## Cum spui la oral
> „Rezistoarele `R1` și `R2` de $6,8\text{ k}\Omega$ ($\approx R_5 \parallel R_4$) au rolul de a egaliza rezistențele pe cele două intrări ale lui `741` pentru a **reduce tensiunea de offset la ieșire** cauzată de curenții de polarizare $I_B$ (scade de la $4,54\text{ mV}$ la $3,39\text{ mV}$). Sursa `V1` se folosește la analiza `DC Sweep` pentru caracteristica de transfer, care arată saturația la $\pm 11,1\text{ V}$ și limitele de intrare liniară ($\pm 5\text{ V}$ la inversor, $\pm 3,3\text{ V}$ la neinversor). În frecvență, amplificatorul merge plat până la banda de trecere de $\approx 316 - 330\text{ kHz}$.”

---

## Legături utile
- Rolul fiecărei piese din schema ta: [[Lab 04 - Amplificatoare cu AO (Schema si Rolul Componentelor)]]
- Comparația finală pentru examen: [[Lab 04 - Comparatie si Pregatire Examen Oral]]

---

## Autoverificare

> [!question]- De ce valoarea lui `R1` și `R2` este exact $6,8\text{ k}\Omega$ și nu $10\text{ k}\Omega$ sau $1\text{ k}\Omega$?
> Pentru că intrarea inversoare (`-`) „vede” în paralel `R5 = 10 kΩ` și `R4 = 20 kΩ`: $R_5 \parallel R_4 = \frac{10 \times 20}{10 + 20} = 6,67\text{ k}\Omega$. Cea mai apropiată valoare standard de rezistor din comerț este **$6,8\text{ k}\Omega$**.

> [!question]- Ce se vede pe osciloscop dacă la amplificatorul neinversor ($A = +3$) aplici un semnal sinusoidal cu amplitudinea $U_{im} = 5\text{ V}$?
> Teoretic ieșirea ar trebui să ajungă la $3 \times 5 = 15\text{ V}$, dar AO se saturează la $\pm 11,1\text{ V}$! Pe osciloscop, vârfurile de sus și de jos ale sinusoidei de ieșire vor fi **tăiate (aplatizate/distorsionate)** la $\pm 11,1\text{ V}$.
