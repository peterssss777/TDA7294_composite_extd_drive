<p align="center">
  <img src="assets/banner.svg" alt="TDA7294 – kompozitní zesilovač s rozšířeným buzením" width="100%">
</p>

## O projektu

Školní projekt: návrh a sestavení **kompozitního výkonového zesilovače** s integrovaným obvodem **TDA7294** a **rozšířeným buzením**. Návrh je zpracovaný v programu **KiCad**.

| Školní projekt | |
|:--|:--|
| Škola | `SPSUL` |
| Obor | `Mechanik elektrotechnik` |
| Autor | `Peter Macej` |
| Vedoucí práce | `Dominik Gerzanič` |
| Školní rok | `3` |

## Princip

U kompozitního zesilovače pracuje několik zesilovacích stupňů uvnitř **jedné společné zpětné vazby**. Jeden stupeň obvykle zajišťuje přesnost, druhý výkon a společná smyčka zmenšuje zkreslení celého zesilovače.

**Zapojení.** Smyčku tvoří operační zesilovač **OPA2134** (IC1A) a výkonový obvod **TDA7294** (IC2). Výstup se přes rezistor R7 vrací na invertující vstup IC1A a dělič R7/R8 určuje celkové zesílení **1 + R7/R8 = 23×** (≈ 27,2 dB). TDA7294 má navíc vlastní zpětnou vazbu R4/R5 se stejným zesílením 23×, takže výstup operačního zesilovače má přibližně úroveň vstupního signálu. Kondenzátor C18 (470 µF) omezuje stejnosměrné zesílení na 1, takže se případný stejnosměrný posun na výstupu nezesiluje. Dvojice R16 ∥ C15 ve zpětné vazbě IC1A slouží ke kmitočtové kompenzaci smyčky.

**Rozšířené buzení.** Výstup TDA7294 je posílen komplementární dvojicí výkonových tranzistorů **2SC5200N** (Q1, NPN) a **2SA1943** (Q2, PNP), jejichž kolektory jsou připojeny přímo na výstup. Napájení výkonových vývodů obvodu vede přes rezistory R1 a R2 (1 Ω). Proud, který obvod odebírá, na nich vytváří úbytek napětí, jenž přes bázové rezistory R14 a R15 (2,2 Ω) otevírá tranzistory. Ty pak převezmou část výstupního proudu a zvětší tak proud dosažitelný do zátěže. Otevírat se začínají při úbytku asi 0,6 V, tedy přibližně od proudu 0,6 A (odhad). Členy R13 + C17 a R12 + C16 (10 Ω + 100 nF) jsou zapojeny paralelně k R2 a R1 jako tlumicí RC členy.

**Cesta signálu**

1. Vstup J1 → R17 (10 kΩ) tvoří s fotorezistorem R18 (A9013) a rezistorem R21 (470 kΩ) dělič; úroveň signálu lze měnit proudem LED D1 (konektor J5).
2. IC1B – napěťový sledovač.
3. C9 (470 nF) + R9 (47 kΩ) – oddělení stejnosměrné složky, dolní mezní kmitočet ≈ 7,2 Hz.
4. IC1A, IC2 a tranzistory Q1, Q2 – kompozitní zesilovač se společnou zpětnou vazbou.
5. Výstup: Zobelův člen R6 + C12 (2,7 Ω + 100 nF), tlumivka L1 (1 µH) s paralelním rezistorem R3 (10 Ω), reproduktor na J2.

**Zapnutí bez lupnutí.** Vývody stand-by a mute obvodu TDA7294 se po zapnutí napájení +15 V uvolňují pomalu přes R10 + C13 (časová konstanta ≈ 0,22 s) a R11 + C14 (≈ 0,47 s). Dioda D2 po vypnutí rychle vybije C14. Stand-by se tak uvolní dříve než mute, v souladu s doporučeným pořadím v katalogovém listu.

## Náhled

<p align="center">
  <img src="https://github.com/user-attachments/assets/bcc1a15e-f91f-4bed-b8b2-206fda4e9e39" alt="Náhled projektu">
</p>

## Parametry

| Parametr | Návrh | TDA7294 (katalogový list) |
|:--|:--|:--|
| Napájecí napětí | ±30 V (výkonová část), ±15 V (OPA2134, stand-by a mute) | až ±40 V |
| Zesílení | 23× (≈ 27,2 dB) | alespoň 24 dB (uzavřená smyčka) |
| Dolní mezní kmitočet vstupu | ≈ 7,2 Hz | – |
| Vstupní citlivost pro plný výkon | ≈ 0,8 V RMS (odhad) | – |
| Výstupní výkon | ≈ 42 W na 8 Ω (odhad) | až 100 W hudebního výkonu (THD 10 %, 8 Ω, ±40 V) |
| Zatěžovací impedance | 4 Ω až 8 Ω | 4 Ω až 8 Ω |
| Zkreslení THD | `doplnit` | – |

Napájení se připojuje na konektor J3 (+30 V, GND, −30 V) a J4 (+15 V, GND, −15 V). Hodnoty napájení, zesílení a mezního kmitočtu vycházejí ze schématu. Odhad výkonu vychází z katalogového listu TDA7294 (min. 60 W na 8 Ω při ±35 V odpovídá úbytku napětí asi 4 V): U ≈ 30 V − 4 V = 26 V, P ≈ U² / (2 · R<sub>L</sub>) ≈ 42 W. Skutečné hodnoty je nutné ověřit měřením.

<details>
<summary><b>Seznam součástek</b></summary>

<br>

| Označení | Hodnota | Použití |
|:--|:--|:--|
| IC1 | OPA2134PA | operační zesilovač (A: smyčka, B: sledovač) |
| IC2 | TDA7294V | výkonový zesilovač |
| Q1, Q2 | 2SC5200N, 2SA1943-O | výstupní tranzistory (rozšířené buzení) |
| R1, R2 | 1 Ω | snímání proudu napájení TDA7294 |
| R14, R15 | 2,2 Ω | báze Q1, Q2 |
| R12, R13, C16, C17 | 10 Ω, 100 nF | tlumicí členy paralelně k R1, R2 |
| R4, R5, C11 | 22 kΩ, 1 kΩ, 22 µF | zpětná vazba TDA7294 (23×) |
| R7, R8, C18 | 22 kΩ, 1 kΩ, 470 µF | společná zpětná vazba (23×) |
| R16, C15 | 470 kΩ, 22 nF | kompenzace smyčky na IC1A |
| C9, R9 | 470 nF, 47 kΩ | oddělení stejnosměrné složky na vstupu |
| R17, R21, R18, D1 | 10 kΩ, 470 kΩ, A9013, LED | vstupní dělič řízený LED |
| C10 | 22 µF | bootstrap |
| R6, C12 | 2,7 Ω, 100 nF | Zobelův člen |
| L1, R3 | 1 µH, 10 Ω | výstupní tlumivka s tlumicím rezistorem |
| R10, C13 | 22 kΩ, 10 µF | stand-by |
| R11, C14, D2 | 47 kΩ, 10 µF, 1N4148 | mute (D2 rychle vybíjí C14) |
| C3, C4, C7, C8 | 100 nF, 1000 µF | blokování napájení ±30 V |
| C1, C2, C5, C6 | 10 nF, 47 µF | blokování napájení ±15 V |
| J1 až J5 | konektory | J1 vstup, J2 reproduktor, J3 ±30 V, J4 ±15 V, J5 LED |

</details>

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
> - Zesilovač se napájí ±30 V při velkém proudu a síťový zdroj, který toto napětí dodává, je životu nebezpečný. S návrhem pracujte jen tehdy, pokud umíte bezpečně zacházet se síťovým napětím, a u školního projektu pod dohledem vyučujícího.
> - Patka obvodu TDA7294 je spojená s −V<sub>S</sub>. Nikdy ji nepřipevňujte na uzemněný chladič nebo kostru bez izolační podložky.
> - Zesilovač poprvé zapněte z proudově omezeného zdroje a s umělou zátěží, ne s reproduktory.
>
> Návrh je poskytován bez záruky, stavba i provoz jsou na vlastní riziko.

## Zdroje

- [TDA7294 – katalogový list (STMicroelectronics)](https://www.st.com/en/product/TDA7294)
- [OPA2134 – katalogový list (Texas Instruments)](https://www.ti.com/product/OPA2134)
- [2SC5200N – katalogový list (Toshiba)](https://toshiba.semicon-storage.com/eu/semiconductor/product/bipolar-transistors/detail.2SC5200N.html)
- [2SA1943 – katalogový list (Toshiba)](https://toshiba.semicon-storage.com/us/semiconductor/product/bipolar-transistors/detail.2SA1943.html)
- [KiCad – návrhový systém pro elektroniku](https://www.kicad.org/)

## Licence

`doplnit`

<!-- Přidejte soubor LICENSE. U hardwaru se často používá CERN-OHL nebo CC BY-SA 4.0. -->

<p align="center">
  <sub>Navrženo v KiCadu · <a href="https://github.com/peterssss777">@peterssss777</a></sub>
</p>
