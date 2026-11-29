# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 88 | 100 |
| WAVE (Errors a Contrast Errors) | 2 | 0 |
| Test klávesnicí | Částečně (chybějící kontrast odkazu, nejednoznačný skip link) | Splněno (plná ovladatelnost, viditelný fokus) |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nízký kontrast výchozí akcentní barvy (`#f0f` na bílém pozadí) | WAVE (Contrast Errors) | `b059952` | 1.4.3 |
| Obecný text odkazů „Odkaz na projekt“ bez kontextu názvu | Ruční kontrola / WAVE | `47671cf a f4524e7` | 2.4.4 |
| Nevyhovující odsazení skip-linku (překrytí obsahu) | Test klávesnicí | `b059952` | 2.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text a tmavší poloprůhledné karty | Ano |
| prefers-contrast: more | Černobílý vysoký kontrast, podtržené odkazy a výrazné okraje/fokus | Ano |
| prefers-reduced-motion: reduce | Vypnuté animace, přechody i plynulé posouvání. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu bez rozostření pozadí | Ano |
| forced-colors: active | Systémové barvy, viditelné okraje a fokus bez stínů | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají vyplněný smysluplný `alt` popisek. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje samostatná audio ani video data. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje multimediální nahrávky s mluveným slovem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video, které by vyžadovalo audiokomentář. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé přenosy. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předem nahrátá videa. |
| 1.3.1 | Info and Relationships | A | Splněno | Správná sémantická struktura (header, nav, main, section, article, table s th/scope). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému čtení a vizuálnímu zobrazení. |
| 1.3.3 | Sensory Characteristics | A | Nevztahuje se | Pokyny se nespoléhají pouze na tvar, velikost nebo umístění. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku bez omezení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní formulářová pole (inputy). |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným prostředkem přenosu informací (odkazy mají podtržení/text). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává žádný automatický zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a pozadí splňuje poměr minimálně 4.5:1 (upraveno po kontrole WAVE). |
| 1.4.4 | Resize Text | AA | Splněno | Text lze zvětšit až na 200 % bez ztráty obsahu či funkčnosti. |
| 1.4.5 | Images of Text | AA | Splněno | Stránka nepoužívá obrázky místo živého textu. |
| 1.4.10 | Reflow | AA | Splněno | Obsah se přizpůsobuje šířce obrazovky, nevzniká nutnost posouvat ve dvou směrech. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Kontrast UI prvků a ohraničení splňuje minimální poměr 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Úprava rozestupů textu v DevTools nezpůsobuje přetékání ani překrývání. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Obsah zobrazený při najetí/fokusu je skrytelný, ovladatelný a stabilní. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celý web je plně ovladatelný pouze pomocí klávesnice. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce nevzniká žádná past na klávesnici, fokus lze libovolně posouvat. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nevyužívá jednostranné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity pro interakci. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje blikající ani posuvný obsah vyžadující zastavení. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční skip-link pro přeskočení na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek v elementu `<title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá přirozenému toku čtení (zhora dolů, zleva doprava). |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Účel každého odkazu je zřejmý z jeho textu nebo kontextu. |
| 2.4.5 | Multiple Ways | AA | Splněno | Navigace v hlavičce a struktura nadpisů poskytují dostatečné možnosti orientace. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky přesně popisují obsah a sekce. |
| 2.4.7 | Focus Visible | AA | Splněno | Aktuální prvek s fokusem je zřetelně zvýrazněn pomocí `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Fokusované prvky nejsou skryty za pevně ukotvenými prvky (sticky header). |
| 2.5.1 | Pointer Gestures | A | Splněno | Interakce nevyžadují složitá vícestopá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Akce ukazovatelské zařízení lze zrušit nebo dokončit až při puštění. |
| 2.5.3 | Label in Name | A | Splněno | Vizuální textové popisky odpovídají programovým názvům prvků. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na pohyb zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nevyžaduje tažení (dragging) prvků. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Klikací plochy odkazů a ovládacích prvků mají dostatečnou velikost. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk dokumentu je nastaven atributem `lang="cs"` v elementu `<html>`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Celý obsah stránky je v českém jazyce. |
| 3.2.1 | On Focus | A | Splněno | Získání fokusu nemění neočekávaně kontext stránky. |
| 3.2.2 | On Input | A | Splněno | Změna hodnoty vstupního prvku nemění neočekávaně kontext. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je konzistentně umístěná na všech částech stránky. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí jsou konzistentně pojmenované a označené. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje specifické sekce nápovědy či podpory. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje interaktivní formuláře ke vkládání dat. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy vyžadující instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře pro validaci uživatelských chyb. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní ani finanční transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nevyžaduje opakované zadávání již zadaných údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašovací proces. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny ovládací prvky mají správně definovanou roli, název a hodnotu. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky nemění stavové zprávy vyžadující aria-live. |