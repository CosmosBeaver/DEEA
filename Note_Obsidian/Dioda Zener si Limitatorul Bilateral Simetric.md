---
tags:
  - baza-teoretica
  - componenta
  - lab05
---

# Dioda Zener și Limitatorul Bilateral Simetric

← Înapoi la [[00_Cuprins_DEEA]]

## 1. Ce este o Diodă Zener?
O **diodă Zener** este un tip special de [[Dioda Semiconductoare|diodă semiconductoare]] care are un „super-talent” în **polarizare inversă**:
- **Polarizată direct** (Anod `+`, Catod `-`): se comportă exact ca o diodă obișnuită de Siliciu — conduce cu o cădere de tensiune de **$U_D \approx 0,65\text{ V}$**.
- **Polarizată invers** (Catod `+`, Anod `-`): în timp ce o diodă normală se distruge dacă depășești tensiunea maximă inversă, dioda Zener este proiectată să intre controlat în **regimul de străpungere Zener**, menținând pe ea o **tensiune aproape perfect constantă ($U_{ZT}$)**!
  - În Lab 05 folosim diodele **`BZV55-B8V2`**, unde **`8V2`** înseamnă chiar tensiunea Zener: **$U_{ZT} = 8,2\text{ V}$**!

```text
  Simbol diodă Zener:
     Anod (A)      Catod (K)
   -----------|>|-----------   (catodul are „aripioare” în formă de Z!)
               Z
```

---

## 2. De ce avem nevoie de limitator în Lab 05 (`CH_I_F`)?
În varianta simplă (`CH_I_O`), nivelurile de ieșire ale [[Comparatorul cu Histerezis si Reactia Pozitiva|comparatorului]] sunt chiar **nivelurile de saturație ale AO `741`** ($\pm 11,1\text{ V}$).
- **Problema**: nivelurile de saturație ale unui AO nu sunt precise — depind de tensiunile de alimentare ($\pm 12\text{ V}$), de temperatură și de la un integrat la altul (pot fi chiar ușor asimetrice!).
- **Soluția (`CH_I_F`)**: punem la ieșirea AO un **limitator bilateral simetric** format din rezistorul **`R3 = 330 Ω`** și două diode Zener identice **`D1, D2` (`BZV55-B8V2`)** conectate **în antiserie (cap-în-cap)** spre masă!

```text
                       R3 = 330 Ω
  Ieșire AO (pin 6) o----/\/\/----+----o Ieșire limitată (nod 19 -> J3)
  (±11,1 V)                       |
                                 === (Catod)
                                 /_\  D2 (BZV55-B8V2)
                                  |  (Anod - nod 15)
                                  |  (Anod)
                                 \_/  D1 (BZV55-B8V2)
                                 === (Catod)
                                  |
                                 GND
```

---

## 3. Cum funcționează limitarea pe ambele polarități?

1. **Când pinul `6` al AO este la saturație pozitivă ($+11,1\text{ V}$)**:
   - **`D2`** (sus) este polarizată **invers** $\Rightarrow$ intră în străpungere Zener la **$U_{ZT} = 8,2\text{ V}$**.
   - **`D1`** (jos) este polarizată **direct** $\Rightarrow$ conduce ca o diodă normală cu **$U_D \approx 0,65\text{ V}$**.
   - Tensiunea la nodul `19` (ieșirea fixată) este suma lor:
$$U_{OH} = +(U_{ZT} + U_D) = +(8,2\text{ V} + 0,65\text{ V}) = \mathbf{+8,85\text{ V}} \quad (\text{simulat: } \mathbf{+8,7\text{ V}})$$

2. **Când pinul `6` al AO este la saturație negativă ($-11,1\text{ V}$)**:
   - Rolurile se inversează simetric! **`D1`** intră în străpungere Zener ($8,2\text{ V}$), iar **`D2`** conduce direct ($0,65\text{ V}$):
$$U_{OL} = -(U_{ZT} + U_D) = -(8,2\text{ V} + 0,65\text{ V}) = \mathbf{-8,85\text{ V}} \quad (\text{simulat: } \mathbf{-8,7\text{ V}})$$

> [!important] Ce rol are rezistorul `R3 = 330 Ω`?
> Este **rezistorul de limitare a curentului**! Pinul `6` al AO vrea să impună $11,1\text{ V}$, iar diodele Zener fixează nodul `19` la $8,7\text{ V}$. Diferența de $11,1 - 8,7 = 2,4\text{ V}$ cade pe `R3`, limitând curentul prin diodele Zener și prin ieșirea AO la $I = \frac{2,4\text{ V}}{330\ \Omega} \approx 7,3\text{ mA}$ (valoare sigură și optimă pentru stabilizarea Zener!). Fără `R3`, diodele ar scurtcircuita ieșirea AO!

---

## Cum spui la oral
> „Limitatorul bilateral simetric din varianta `CH_I_F` conține două diode Zener identice `BZV55-B8V2` ($U_{ZT} = 8,2\text{ V}$) legate în antiserie și un rezistor `R3 = 330 Ω` de limitare a curentului. Pe fiecare polaritate, o diodă lucrează în străpungere Zener ($8,2\text{ V}$) și cealaltă în conducție directă ($\approx 0,65\text{ V}$), fixând precis și simetric nivelurile de ieșire la $\pm(U_{ZT} + U_D) \approx \pm 8,7 - 8,85\text{ V}$ — independente de variațiile saturației AO. Deoarece pragurile sunt $U_P = \beta U_O$, scăderea nivelurilor de ieșire fixează și micșorează automat și pragurile de comutare (de la $\pm 2,4\text{ V}$ la $\pm 1,9\text{ V}$).”

---

## Legături utile
- Comparație cu dioda obișnuită: [[Dioda Semiconductoare]]
- Aplicat în schema Lab 05: [[Lab 05 - Comparator cu Histerezis Inversor (Schema si Componente)]]
- Rezultate `CH_I_O` vs `CH_I_F`: [[Lab 05a - Comparator Nefixat vs Fixat (CH_I_O si CH_I_F)]]

---

## Autoverificare

> [!question]- De ce avem nevoie de DOUĂ diode Zener în antiserie în loc de o singură diodă Zener spre masă?
> Dacă am pune o singură diodă Zener, pe o polaritate ar limita la $+8,2\text{ V}$ (Zener), dar pe polaritatea opusă ar conduce direct și ar limita la doar **$-0,65\text{ V}$** (limitare asimetrică!). Cu două diode identice puse cap-în-cap obținem o limitare **bilaterală și perfect simetrică** ($\pm 8,7\text{ V}$).

> [!question]- Ce s-ar întâmpla dacă am înlocui `D1` și `D2` (`8V2`) cu diode Zener de $5,1\text{ V}$?
> Nivelurile de ieșire s-ar fixa mai jos, la $\pm(5,1 + 0,65) = \pm 5,75\text{ V}$, iar pragurile de basculare $U_{PH}, U_{PL} = \beta \cdot U_O$ s-ar îngusta proporțional (la $\approx \pm 1,25\text{ V}$)!
