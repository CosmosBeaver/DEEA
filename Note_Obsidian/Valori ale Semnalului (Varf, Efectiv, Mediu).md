---
tags:
  - baza-teoretica
  - semnale
---

# Valori ale Semnalului (Vârf, Efectiv, Mediu, Ondulație)

← Înapoi la [[00_Cuprins_DEEA]]

În [[Lab 03 - Redresor Bialternanta in Punte (Ghid Complet)|Lab 03]] apar mai multe notații pentru tensiune ($U_{sm}$, $U_s$, $U_{om}$, $U_O$, $U_{o\sim vv}$, $U_{oef\sim}$). Dacă știi ce reprezintă fiecare, jumătate din examen e deja câștigat!

---

## 1. Pentru un semnal sinusoidal curat (intrarea `V1`)

- **Valoarea de vârf / Amplitudinea ($U_m$ sau $U_{sm}$)**: cel mai înalt punct al sinusoidei față de $0\text{ V}$.
  - În Lab 03: **$U_{sm} = 16,97\text{ V}$**.
- **Valoarea efectivă / RMS ($U_{ef}$ sau $U_s$)**: echivalentul în curent continuu care ar produce aceeași căldură într-un [[Rezistorul si Rezistenta de Sarcina|rezistor]]. Pentru o sinusoidă:
$$U_{ef} = \frac{U_m}{\sqrt{2}} \approx \frac{U_m}{1,414} \quad \Longleftrightarrow \quad U_m = U_{ef} \cdot \sqrt{2}$$
  - De aceea în Lab 03 scrie: $U_s = 12\text{ V}$ efectiv $\Rightarrow U_{sm} = 12 \times 1,414 = 16,97\text{ V}$ vârf!
- **Valoarea medie** a unei sinusoide pure este **$0\text{ V}$** (partea pozitivă o anulează pe cea negativă).

---

## 2. Pentru un semnal redresat (ieșirea punții)

Un semnal redresat (cu sau fără [[Condensatorul si Filtrul Capacitiv|filtru capacitiv]]) **nu este încă o linie perfect dreaptă**. El poate fi gândit ca suma a două componente:

$$\text{Semnal de ieșire} = \underbrace{U_O}_{\text{Componenta continuă (utilă)}} + \underbrace{u_{o\sim}(t)}_{\text{Componenta ondulatorie (nedorită)}}$$

| Simbol | Denumire | Ce reprezintă intuitiv | Cu ce se măsoară |
| :--- | :--- | :--- | :--- |
| **$U_{om}$** | Valoare de vârf la ieșire | Cel mai înalt punct al tensiunii de ieșire (față de $0\text{ V}$) | [[Osciloscopul (XSC1)]] pe **DC** |
| **$U_O$** | Valoare medie (DC) | Nivelul mediu „util” de curent continuu | [[Multimetrul (XMM1)]] pe **DC (`—`)** |
| **$U_{o\sim vv}$** | Amplitudine vârf-la-vârf a ondulației | Diferența între maximul și minimul „valurilor” ($U_{max} - U_{min}$) | [[Osciloscopul (XSC1)]] (ideal pe **AC**, cu cursoare) |
| **$U_{oef\sim}$** | Valoare efectivă a ondulației | „Mărimea” medie pătratică a fluctuațiilor AC rămase peste DC | [[Multimetrul (XMM1)]] pe **AC (`~`)** |

```text
  u_o(t)
   ^
Uom|  /\    /\    /\   <- maximul ondulației (vârf)
Uo |--/-\--/-\--/-\--  <- valoarea medie U_O (ce vede multimetrul pe DC)
   |     \/    \/      <- minimul ondulației; diferența (max - min) = Uo~vv
 0 +-----------------> t
```

> [!important] Atenție la diferența $U_{oef}$ vs $U_{oef\sim}$!
> - **$U_{oef}$** (fără tildă) = valoarea efectivă a **întregului** semnal redresat (DC + ondulații).
> - **$U_{oef\sim}$** (cu tildă `~`) = valoarea efectivă **doar a componentei ondulatorii** (AC), adică exact ce indică [[Multimetrul (XMM1)]] pus pe modul `~` (AC).

---

## Cum spui la oral
> „Tensiunea de intrare are $12\text{ V}$ efectiv, ceea ce corespunde unei valori de vârf de $16,97\text{ V}$ ($12\sqrt{2}$). La ieșirea redresorului, tensiunea are o componentă continuă utilă $U_O$ (măsurată cu multimetrul pe DC) și o componentă ondulatorie nedorită, caracterizată de amplitudinea vârf-la-vârf $U_{o\sim vv}$ (pe osciloscop) și valoarea efectivă $U_{oef\sim}$ (multimetru pe AC).”

---

## Legături utile
- Semnalul de pornire: [[Curent Alternativ vs Curent Continuu]]
- Cum evaluăm cât de mică e ondulația: [[Factorul de Ondulatie si Randamentul]]
- Aparatele care măsoară aceste valori: [[Osciloscopul (XSC1)]], [[Multimetrul (XMM1)]]

---

## Autoverificare

> [!question]- De ce în Multisim sursa `V1` este setată la `16.97V`, deși în enunț se spune că tensiunea efectivă este $U_s = 12\text{ V}$?
> Sursa `AC_POWER` / `AC_VOLTAGE` din această schemă Multisim cere valoarea de **vârf (Peak)**, iar $U_{sm} = U_s \cdot \sqrt{2} = 12 \times 1,4142 \approx 16,97\text{ V}$.

> [!question]- Cum se leagă $U_O$, $U_{om}$ și $U_{o\sim vv}$ în cazul redresorului cu filtru capacitiv (undă aproximativ triunghiulară / dinți de fierăstrău)?
> Nivelul mediu $U_O$ este exact la mijlocul ondulației: $U_O \approx U_{om} - \frac{U_{o\sim vv}}{2}$.
