# Jakub Kubíček – osobní stránka

Responzivní a přístupná osobní webová prezentace vytvořená v čistém HTML5 a CSS3. Stránka představuje moje studium na Střední průmyslové škole elektrotechnické v Ječné ulici, vybrané programátorské projekty, přehled technických dovedností a kontaktní údaje.

- **Nasazená verze (GitHub Pages):** <https://kuba852cz.github.io/osobni-stranka/>

## Struktura projektu

- `index.html` – sémantická struktura stránky (`header`, `nav`, `main`, `section`, `article`, `footer`) s podporou klávesnicové navigace a čteček obrazovky
- `style.css` – stylopis postavený na CSS proměnných v `:root`, přístupu *mobile-first* a pravidlech přístupnosti
- `img/` – optimalizovaná profilová fotografie a náhledy projektů
- `ACCESSIBILITY.md` – podrobná zpráva o přístupnosti, výsledky měření a kontrola kritérií WCAG 2.2
- `README.md` – základní dokumentace projektu a přehled pravidel *Media rules*
- `.github/workflows/pages.yml` – automatické nasazení webu na GitHub Pages přes GitHub Actions

## Media rules

| Media rule | Co se mění a proč |
| --- | --- |
| `@media (min-width: 40em / 60em / 80em)` | Postupně přepíná navigaci na vodorovný řádek a skládá sekce i karty projektů do více sloupců, aby se obsah přehledně přizpůsobil od malého mobilu po široký monitor bez vodorovného posuvníku. |
| `@media (hover: hover)` | Aktivuje `:hover` efekty u odkazů v navigaci pouze na zařízeních s kurzorem (myš/touchpad), aby efekt nezůstával zaseknutý po klepnutí na dotykovém displeji. |
| `@media (prefers-color-scheme: dark)` | Přepisuje barevné proměnné v `:root` na tmavou paletu se zachováním dostatečného kontrastu (WCAG AA), aby stránka v tmavém režimu systému neoslňovala. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast barev na úroveň WCAG AAA, ruší stíny, zesiluje okraje prvků na `2px` a podtrhuje odkazy v textu, aby byly prvky i text snadno čitelné pro uživatele se slabším zrakem. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná plynulé rolování stránky (`scroll-behavior: auto`) a zkracuje animace i přechody na minimum, aby pohyb na stránce nezpůsoboval nevolnost nebo nesoustředěnost. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí karet plnou barvou a ruší rozostření (`backdrop-filter: none`), aby přes text neprosvítalo pozadí a nezhoršovala se čitelnost. |
| `@media (forced-colors: active)` | Přidává kartám, navigačním tlačítkům a tabulce ostré rámečky v systémové barvě `CanvasText` a zvýrazňuje fokus přes `Highlight`, protože režim vynucených barev automaticky odstraňuje stíny (`box-shadow`). |
| `@media (prefers-contrast: more) and (prefers-color-scheme: dark)` | Kombinuje tmavé pozadí s čistě bílým písmem a okraji, aby při současném zapnutí tmavého režimu a vyššího kontrastu nedošlo k přepnutí zpět na světlé schéma. |

## Spuštění a testování

1. Otevři soubor `index.html` v prohlížeči (přímo nebo přes rozšíření *Live Server* ve VS Code), případně otevři živou verzi na [GitHub Pages](https://kuba852cz.github.io/osobni-stranka/).
2. V prohlížeči Chrome nebo Edge otevři **DevTools (`F12`)**, stiskni **`Ctrl + Shift + P`**, vyhledej **`Show Rendering`** a v panelu *Rendering* otestuj jednotlivé volby v sekci **Emulate CSS media feature**.