---
title: "Nederlandse vertaling van de theologische Summa nu helemaal beschikbaar"
date: 2026-12-11T20:14:59+01:00
categories: 
  - "blog"
tags:
  - "theologie"
  #- "vrijheid"
  #- "politiek"
  #- "liturgie"
  - "traditie"
  #- "biecht"
  #- "ethiek"
  #- "aanbidding"
  #- "sacramenten"
  #- "paus"
  #- "vlaanderen"
  #- "opvoeding"
  #- "verbeelding"
  #- "gebed"
  #- "boeken"
  #- "films"
  #- "bijbel"
  #- "woke"
  #- "antwerpen"
  - "publicaties"
  #- "kerstmis"
  #- "pasen"
  - "kerkleer"
  #- "onderwijs"
  #- "islam"
  #- "leven"
  #- "synode"
coverImage: "book5.png"
---

AI brengt wel wat teweeg. Niet alleen wijdt de Paus er een encycliek aan, het helpt ook scholastieke naslagwerken toegankelijk te maken. Zo heb ik onlangs het project afgerond om de *Summa Theologiae* van de Heilige Thomas van Aquino in het Nederlands online (en in druk) beschikbaar te maken.

Het project en bijhorende website werd gelanceerd in 2019. Op dat moment was de (gedeeltelijke) Nederlandse vertaling van de *Summa Theologiae* op internet enkel beschikbaar als [ingescande boekuitgave](https://ilorentz.org/beenakker/Summa/) in PDF-formaat. Tot midden 2026 verwerkte ik, samen met een tiental wisselende vrijwilligers en met onregelmatige tussenpozen, iets meer dan de helft van de Nederlandse vertaling door manuele correctie van de originele tekstherkenning. In 2026 vatte ik het plan op AI in te schakelen en dankzij een verbeterde tekstherkenning en -correctie kwam de ganse Nederlandse vertaling uit 1933 online beschikbaar.

In de tweede helft van 2026 volgde een tweede AI-project: het aanvullen van de ontbrekende vertalingen. Een vector-database vulde ik met de bestaande vertalingen, zodat ik het model dat de vertalingen levert (gpt-5.6-luna) voor elke te vertalen zin een vijftal gelijkaardige reeds vertaalde zinnen als context kon leveren, teneinde de terminologie en stijl consistent te houden. Ook het *Latijns-Nederlands Lexicon* van pater Axters, dat [online kan worden geraadpleegd](https://www.ensie.nl/scholastiek-lexicon), is hierbij ingezet.

De volledige uitgave is beschikbaar op de website: <https://summa.gelovenleren.net>

De uitgave kan ook in gedrukte versie worden aangekocht:

-   Prima Pars, A4 499 blz, €28,95 <https://www.boekenbestellen.nl/boek/summa-theologiae-prima-pars-ai>
-   Prima Secundae, A4 509 blz, €28,95 <https://www.boekenbestellen.nl/boek/summa-theologiae-prima-secundae-ai>
-   Secunda Secundae, A4 737 blz, €36,95 <https://www.boekenbestellen.nl/boek/summa-theologiae-secunda-secundae-ai>
-   Tertia Pars, A4 474 blz, €27,95 <https://www.boekenbestellen.nl/boek/summa-theologiae-tertia-pars-ai>
-   Supplementum, A4 391 blz, €24,95 <https://www.boekenbestellen.nl/boek/summa-theologiae-supplementum-ai>

Totaal: 2610 blz, €147,75 (nee, u krijgt geen kortingen, want alle prijzen dekken louter de drukkosten!)

De teksten die door AI werden vertaald, zijn aangeduid met een robot-icoontje 🤖, zowel online als in de gedrukte versie.

Deze vertaling vertoont zeker nog gebreken, met name in het gebruik van theologisch geladen terminologie, maar AI-modellen worden jaarlijks krachtiger, dus wie weet volgt er nog een verbeterde versie!

Voor wie graag de technische achtergrond bekijkt, heb ik alle werkbestanden hier gepubliceerd: <https://github.com/vicmortelmans/summa-translation>

Het was heel wat werk, zeker omdat het voor mij ook allemaal redelijk nieuw terrein is, waarbij ik dus veel heb opgestoken over de toepassing van AI voor vertaalwerk. Mijn toolset heb ik daarom bewust primitief gehouden. Hoewel het resultaat de toets van een wetenschappelijke evaluatie (hetzij vanuit taalkundig, theologisch of informatiewetenschappelijk oogpunt) niet zal kunnen doorstaan, durf ik het wel als een geslaagde *proof of concept* publiceren. Wat mij het meest verbaast is hoe kostenefficiënt AI-toepassingen kunnen zijn. Het ganse te vertalen volume besloeg 64000 zinnen, maar zelfs voor een werk van deze omvang, was de effectieve AI-kostprijs voor het vertaalwerk (aangerekend per *token*) verwaarloosbaar: net geen $11 kostte het me voor de ganse vertaalslag!

-   31,879,514 input tokens
-   2,619,157 output tokens
-   $10.96 total cost

