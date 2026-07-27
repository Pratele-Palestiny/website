# Web Přátelé Palestiny (pratelepalestiny.cz)

## Struktura webu
```
┌── /
├── /en
├── /arabic
├── /about
├── /kontakt
├── /nabor
├── /udalosti
│   ├── /udalost1
│   └── /udalost2
├── /clanky
│   ├── /clanek1
│   └── /clanek2
├── /zpravy
│   ├── /zprava1
│   └── /zprava2
├── /petice
│   ├── /petice1
│   └── /petice2
├── /dotaznik
│   ├── /dotaznik1
│   └── /dotaznik2
├── /nakba
├── /historie
├── /genocida
├── /kampan1
└── /kampan2
```

Některé stránky jsou content collections zobrazující seznam previews daného obsahu.

- Události
- Články
- Zprávy
- Petice

každá sekce zobrazuje náhledy, náhled vede na stránku obsahu.

## Homepage

- navbar
- uvodni obrazek, asi s nejakym textem
- udalosti
- zpravy
- clanky
- fotogalerie
- recent kampaně
- kdo jsme
- ve spolupráci s
- za podpory od
- footer

# Progress

# Roadmap

- [ ] Prozkoumat Instatic hosting a kolaborace
- [ ] Prozkoumat content kolekce v instatic, previews a rendering
- [ ] Prozkoumat font management v instatic
- [ ] Prozkoumat styling v instatic
- [ ] Prozkoumat správu contentu v instatic
- [ ] Rozhodnout, jestli je Instatic vhodnou volbou pro SPP
    - sepsat náš posudek, proč jsme se rozhodlx, jaké jsou pozitiva...
    - alternativy jsou WordPress, Webflow, Framer, Wix, ..., Astro.js

V případě, že se rozhodneme pro Instatic je další postup následující:

## 1.

- [ ] Funkční homepage
    - [ ] Navbar kterej se rozbaluje
    - [ ] Footer
    - [ ] Sekce about, nábor, kdo jsme, ...
- [ ] Funkční content collections
    - [ ] Články
    - [ ] Zprávy
    - [ ] Události
- [ ] Stránky About, Kontakt, Nábor

## 2. 

- [ ] Preview content collections na homepage
    - [ ] Události - vymyslet kolik se jich tam bude zobrazovat v závislosti na tom jestli jsou upcoming nebo ne
    - [ ] Články
    - [ ] Zprávy
    - [ ] Zamyslet se nad pořadím, těhle tří sekcí, jestli ho nechceme také automatizovat
    - [ ] Layout vhodný pro dané médium, třeba plakát na událost je A4
    - [ ] Komprese obrázků, previews i stáhnutelné originální soubory
- [ ] Fungující nábor formulář, odesílající data na email SPP
- [ ] Fungující formulář "dostávejte od nás updates"
    - [ ] rozmyslet kde na stránkách bude

## 3.

- [ ] Styling stránky podle návrhu Igora a Hynka
- [ ] Framework pro psaní kampaní
    - [ ] Rozmyslet jak můžeme členstvu SPP ulehčit psaní celých kampaní k danému tématu, typicky složených z mnoha podstránek
    - [ ] Rozmyslet optimální strukturu/layout kampaně, kterou by pak byla povinnost dodržet. Chceme dát členstvu volnost a zároveň zajistit, že to ten web přechroustá ideálně bez pomoci administrátora.
- [ ] deployment na server

## Do budoucna

Do budoucna je možný implementovat něco z tohohle, případně prozkoumat jestli to Instatic umí automaticky.

- [ ] /dotazníky
- [ ] /umeni
- [ ] /tiskove-zpravy s pripadnou automatizaci na CTK
- [ ] /rss.xml
- [ ] email server
- [ ] email marketing service
- [ ] bot preposilajici updates (Signal, WhatsApp, DC, Telegram, ...)