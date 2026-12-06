<p align="center">
  <img src="assets/banner.svg" alt="TDA7294 – kompozitní zesilovač s rozšířeným buzením" width="100%">
</p>

## O projektu

Školní projekt: návrh **kompozitního výkonového zesilovače** s integrovaným obvodem **TDA7294** a **rozšířeným buzením**. Návrh je zpracovaný v programu **KiCad**.

| Školní projekt | |
|:--|:--|
| Škola | `SPSUL` |
| Obor | `Mechanik elektrotechnik` |
| Autor | `Peter Macej` |
| Vedoucí práce | `Dominik Gerzanič` |
| Školní rok | `3` |

## Princip

U kompozitního zesilovače pracuje několik zesilovacích stupňů uvnitř **jedné společné zpětné vazby**. Jeden stupeň obvykle zajišťuje přesnost, druhý výkon a společná smyčka zmenšuje zkreslení celého zesilovače.

**Rozšířené buzení.** `2SA1943/2SC5200`

<!-- Stručně popište, co rozšířené buzení v tomto návrhu přináší (např. vyšší výstupní proud, práci do nižší impedance, větší rezervu) a jak je řešeno. -->

**Obvod TDA7294** je monolitický zesilovač třídy AB v pouzdře Multiwatt15, určený pro Hi-Fi použití. Nabízí:

- koncový stupeň s tranzistory DMOS, nízké zkreslení a nízký šum,
- vestavěné funkce mute a stand-by bez lupanců při zapnutí a vypnutí,
- tepelnou a zkratovou ochranu.

## Náhled

<p align="center">
  <img src="https://github.com/user-attachments/assets/bcc1a15e-f91f-4bed-b8b2-206fda4e9e39" alt="Náhled projektu">
</p>

## Parametry

| Parametr | Návrh | TDA7294 (katalogový list) |
|:--|:--|:--|
| Napájecí napětí | `doplnit` | až ±40 V |
| Výstupní výkon | `doplnit` | až 100 W hudebního výkonu (THD 10 %, 8 Ω, ±40 V) |
| Zatěžovací impedance | `doplnit` | 4 Ω a 8 Ω |
| Zesílení | `doplnit` | alespoň 24 dB (uzavřená smyčka) |
| Zkreslení THD | `doplnit` | – |

## Jak projekt otevřít

1. Nainstalujte [KiCad](https://www.kicad.org/download/) (doporučena aktuální stabilní verze).
2. Stáhněte repozitář příkazem

   ```bash
   git clone https://github.com/peterssss777/TDA7294_composite_extd_drive.git
   ```

   nebo přes **Code → Download ZIP**.
3. V KiCadu otevřete soubor `.kicad_pro` ze složky `Kicad project` (**Soubor → Otevřít projekt…**).

Název složky obsahuje mezeru, v terminálu ho proto zadejte v uvozovkách: `cd "Kicad project"`.

Obsah repozitáře:

```text
.
├── Kicad project/   projekt KiCad
├── assets/          obrázky do README
└── README.md
```

## Výsledky a závěr

`doplnit`

<!-- Doplňte naměřené hodnoty (kmitočtová charakteristika, THD+N, výstupní výkon), fotografie hotového zesilovače a krátké zhodnocení: co se podařilo a co by šlo zlepšit. -->

## Bezpečnost

> [!WARNING]
> **Jde o výkonový zesilovač.**
>
> - Obvod TDA7294 lze napájet až ±40 V při velkém proudu a síťový zdroj, který ho napájí, je životu nebezpečný. S návrhem pracujte jen tehdy, pokud umíte bezpečně zacházet se síťovým napětím, a u školního projektu pod dohledem vyučujícího.
> - Patka obvodu je spojená s −V<sub>S</sub>. Nikdy ji nepřipevňujte na uzemněný chladič nebo kostru bez izolační podložky.
> - Zesilovač poprvé zapněte z proudově omezeného zdroje a s umělou zátěží, ne s reproduktory.
>
> Návrh je poskytován bez záruky, stavba i provoz jsou na vlastní riziko.

## Zdroje

- [TDA7294 – katalogový list (STMicroelectronics)](https://www.st.com/en/product/TDA7294)
- [KiCad – návrhový systém pro elektroniku](https://www.kicad.org/)

## Licence

`doplnit`

<!-- Přidejte soubor LICENSE. U hardwaru se často používá CERN-OHL nebo CC BY-SA 4.0. -->

<p align="center">
  <sub>Navrženo v KiCadu · <a href="https://github.com/peterssss777">@peterssss777</a></sub>
</p>
