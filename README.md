# Interaktívne hodiny nemeckého jazyka

**Web:** https://mlajgut.github.io/nemcina/

Súbor interaktívnych vyučovacích hodín nemeckého jazyka pre gymnázium. Každá hodina je samostatná webová stránka, ktorá funguje priamo v prehliadači – na počítači, tablete aj mobile – bez inštalácie a bez prihlasovania. Hodiny sú postavené zo staníc so slovíčkami, úlohami, bodmi (XP), testom a mini hrou.

## Cieľová skupina

| Trieda | Forma štúdia | Jazyk pokynov |
|---|---|---|
| 2. ročník (II.A, II.B, II.C) | štvorročné gymnázium | slovenčina / maďarčina (prepínač v hodine) |
| IV.E | obchodná akadémia | slovenčina / maďarčina (prepínač v hodine) |
| Kvarta | osemročné gymnázium | slovenčina / maďarčina (prepínač v hodine) |

## Hodiny

### 2. ročník

| # | Hodina | Obsah |
|---|---|---|
| 1 | [Servus, Wien! – exkurzia do Viedne](https://mlajgut.github.io/nemcina/hodiny/ii-wien-exkurzia.html) | Príprava na exkurziu (A1.1): pamiatky a zaujímavosti Viedne, orientácia v meste (links/rechts/geradeaus), čísla a ceny do 20 €, dva rozhovory na vianočných trhoch, test a mini hra |

### Všetky skupiny

| # | Hodina | Obsah |
|---|---|---|
| 1 | [Weihnachten und Neujahr](https://mlajgut.github.io/nemcina/hodiny/weihnachten-neujahr.html) | Vianoce a Nový rok (A1): slovná zásoba s výslovnosťou, tradície na Slovensku, v Nemecku a Rakúsku, piesne Stille Nacht a Leise rieselt der Schnee, vianočný list, test a mini hra; vstup s kódom hodiny, meno, trieda a PIN |

## Ako hodiny fungujú

- Hodina sa otvorí kliknutím na odkaz – netreba nič inštalovať ani sa registrovať.
- Postup žiaka (splnené úlohy, body) sa ukladá v jeho prehliadači (localStorage).
- Väčšina hodín nezbiera ani neodosiela odpovede žiakov. Hodiny s prihlásením (meno, trieda a PIN, napr. *Weihnachten und Neujahr*) posielajú postup, výsledok a písomné odpovede do školskej Google tabuľky vyučujúceho, aby žiak mohol pokračovať aj doma. Iné údaje sa nezbierajú. PIN sa v tabuľke ukladá len ako odtlačok.
- Zverejnené sú žiacke verzie hodín; učiteľské verzie s metodickými poznámkami a učiteľským panelom nie sú súčasťou repozitára.

## Štruktúra repozitára

```
index.html        rozcestník – zoznam všetkých hodín
hodiny/           jednotlivé hodiny (každá je samostatný HTML súbor)
README.md         tento popis
LICENSE.md        licencia
```

## Použitie umelej inteligencie

Pri tvorbe hodín bola použitá umelá inteligencia (Claude, Anthropic). Didaktický zámer, obsah a výsledné hodiny pripravil, upravil a overil autor.

## Autor a licencia

**Miroslav Lajgút**
Gymnázium Ivana Kraska – Ivan Krasko Gimnázium a Obchodná akadémia – Kereskedelmi Akadémia, Rimavská Sobota

© 2026 Miroslav Lajgút. **Všetky práva vyhradené.**

Žiaci môžu hodiny voľne používať na učenie. Učitelia školy Gymnázium Ivana Kraska – Ivan Krasko Gimnázium a Obchodná akadémia – Kereskedelmi Akadémia, Rimavská Sobota smú hodiny bez ďalšieho súhlasu používať vo vyučovaní v nezmenenej podobe. Akékoľvek úpravy, ďalšie šírenie alebo iné použitie sú možné len s písomným súhlasom autora. Podrobnosti sú v súbore [LICENSE.md](LICENSE.md).
