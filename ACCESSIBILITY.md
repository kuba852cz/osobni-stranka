# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 1 Alert | 0 Errors, 0 Contrast Errors, 0 Alert |
| Test klávesnicí | Bez problemu | Bez problemu |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Například: odkaz „Více“ bez popisu | WAVE | `a1b2c3d` | 2.4.4 |
| Neplatný zápis `.skip-link` a chyby v CSS (`overflow-x: none`, zatoulaný text) | Kontrola CSS a klávesnice | `7780c67` | 2.4.1 |
| Stejný text odkazů *„Odkaz na hru a veškerou dokumentaci“* u všech projektů | Kontrola HTML | `730a10e` | 2.4.4 |
| Chybějící `lang="en"` u názvů projektů a úprava `alt` textu | WAVE a audit WCAG | `77da747` | 3.1.2 / 1.1.1 |
| Chybějící viditelné zvýraznění odkazů v navigaci při fokusu klávesnicí a najetí myší | Kontrola ovládání klávesnicí (Tab) | `c8f29ac` | 2.4.7 / 2.3.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, vše čitelné | V pořádku |
| prefers-contrast: more | Vyšší kontrast textu a výraznější ohraničení | V pořádku |
| prefers-reduced-motion: reduce | Vypnuto plynulé rolování a animace | V pořádku |
| prefers-reduced-transparency: reduce | Pozadí prvků bez průhlednosti | V pořádku |
| forced-colors: active | Systémová paleta barev, zřetelné rámečky i fokus | V pořádku |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny `<img>` mají popisný `alt` bez opakování nadpisu. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), nadpisy `h1`–`h3` a tabulka s `caption` a `scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu pořadí i bez CSS. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný text neodkazuje jen na barvu, tvar nebo polohu. |
| 1.3.4 | Orientation | AA | Splněno | Web funguje na výšku i na šířku bez omezení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy a karty mají rámečky, v `prefers-contrast` i podtržení. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu splňuje min. 4,5 : 1 (ověřeno přes WAVE a Lighthouse). |
| 1.4.4 | Resize Text | AA | Splněno | Relativní jednotky (`rem`, `em`), text se při 200 % neořezává. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je v HTML, ne v obrázcích. |
| 1.4.10 | Reflow | AA | Splněno | Při 400 % (320 px) nevzniká vodorovný posuvník stránky. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, tlačítek i `:focus-visible` mají dostatečný kontrast. |
| 1.4.12 | Text Spacing | AA | Splněno | Zvětšení `line-height`, `letter-spacing` a `word-spacing` v DevTools nerozbije layout. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou žádné tooltipy ani obsah na hover/focus. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a obal tabulky (`tabindex="0"`) jsou ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus se nikde nezasekne, stránku lze projít tam i zpět (`Tab` / `Shift+Tab`). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící ani posuvný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku je `.skip-link` (*Přejít na obsah*) vedoucí na `#obsah` (po opravě CSS). |
| 2.4.2 | Page Titled | A | Splněno | Element `<title>` výstižně popisuje stránku (*Jakub Kubíček – osobní stránka*). |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá logickému pořadí prvků v HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný a rozlišený text (po úpravě odkazů u her). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli web z více stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Každá sekce i karta projektu má jasný nadpis (`h1`–`h3`). |
| 2.4.7 | Focus Visible | AA | Splněno | Interaktivní prvky mají výrazný obrys přes `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není fixní (`sticky`/`fixed`) hlavička ani překryv zakrývající fokus. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotyková gesta ani složité tahy. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až při uvolnění tlačítka myši/dotyku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupnému názvu v HTML. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá senzory pohybu ani naklánění zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádná funkce vyžadující přetahování prvků myší. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají velký `padding` a mezery, klikací plochy přesahují 24 × 24 px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element `<html>` má nastavený atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické názvy projektů v českém textu jsou označeny atributem `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Přesunutí fokusu na odkaz nebo obal tabulky nevyvolá neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupní formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace v `<header>` má stálé umístění i pořadí odkazů. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné komponenty (karty projektů, odkazy) jsou jednotně pojmenované i stylované. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá více podstránek ani blok nápovědy. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář ani validace vstupů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář s chybovými hláškami. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce neprobíhá vícekrokové zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity sémantické prvky HTML5 (`nav`, `main`, `section`, `article`, `table`, `th`, `a`) a `role="region"` s `aria-label` u tabulky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje dynamické stavové zprávy ani notifikace. |