# Osobní stránka – Matouš Hruška

Osobní webová prezentace vytvořená v rámci studia na Střední průmyslové škole elektrotechnické v Ječné. Prezentuje mé osobní informace, projekty a technické dovednosti.

## Odkazy
- **Živá verze (GitHub Pages):** https://h-matous.github.io/osobni-stranka/
- **Repozitář GitHub:** https://github.com/h-matous/osobni-stranka

## Popis stránky
Web je postaven jako moderní jednostránkový portfoliový web. Využívá gridové rozložení karet, podporu světlého i tmavého režimu a splňuje pravidla přístupnosti podle WCAG 2.2 na úrovni AA.

## Media rules

| Pravidlo (Media Query) | Účel a chování na stránce |
| :--- | :--- |
| `@media (min-width: 40em)` | Zvětší odsazení obsahu a srovná odkazy v navigaci vedle sebe do řádku. |
| `@media (min-width: 56em)` | Zarovná hlavní části stránky na střed s maximální šířkou a rozloží karty projektů do dvou sloupců. |
| `@media (min-width: 82em)` | Zvětší maximální šířku stránky a rozdělí karty projektů do tří sloupců. |
| `@media (prefers-color-scheme: dark)` | Přepne barvy pozadí, textu i karet do tmavého režimu podle nastavení systému. |
| `@media (prefers-contrast: more)` | Nastaví vysoký černobílý kontrast, zruší průhlednosti a zvýrazní ohraničení prvků. |
| `@media (prefers-reduced-motion: reduce)` | Vypne animace karet a plynulé posouvání stránky. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí poloprůhledné pozadí a rozostření karet plnou barvou. |
| `@media (forced-colors: active)` | Přizpůsobí barvy karet, odkazů a focus rámečků systémovému režimu vysokého kontrastu. |