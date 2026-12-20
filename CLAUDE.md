# Osobní web vaclavkotvalt.cz

Statický web na GitHub Pages (větev `main`), bez build kroku.
Když nasazení „pages build and deployment“ selže, opakovaný běh znovu spustí jen sestavení a nasazení zůstane
přeskočené - web se aktualizuje až dalším commitem do `main`.

- `index.html` - hlavní stránka (CZ/EN přepínač přes `.cs` / `.en`)
  Kontaktní formulář posílá přes FormSubmit (`formsubmit.co/ajax/<e-mail>`) na vaclav.kotvalt@gmail.com;
  služba se aktivuje potvrzovacím e-mailem po prvním odeslání.
- `kvartaly/` - nástroj Podobné kvartály; data `kvartaly/data.json` generuje
  `.github/workflows/update-macro-data.yml` přes FRED API (secret `FRED_API_KEY`)
- `olympiada/` - stránka o Ekonomické olympiádě (výsledky, Test Master, setkání s prezidentem, na webu (síň slávy EO), na sociálních sítích, média).
  Odkazy na ni vedou z Úspěchů, od Test Mastera a z upoutávky nad Kontaktem; je v sitemapě.
- `rebalancing/` - nástroj Rebalancování portfolií (řešení case study, smyšlená data; jméno zadavatele case study nikde neuvádět).
  Výpočet v `rebalancing/engine.js` (testy `node --test rebalancing/test.mjs`), čtení Excelu `io.js`, zobrazení
  `index.html`. Ceny ETF a kurzy ČNB stahuje každý pracovní den `.github/workflows/update-market-data.yml`;
  ostatní ISINy dohledává Cloudflare Worker (`rebalancing/worker/`, nasazený ručně, adresa ve `WORKER_URL`).
  Je v sitemapě.
- `zapisnik/` - Zápisník: krátké analýzy, myšlenky a mini projekty. `zapisnik/index.html` je seznam zápisků
  (nejnovější nahoru), každý zápisek má vlastní složku `zapisnik/<slug>/index.html` s obrázky vedle sebe
  (grafy ve verzi `-cs.png` a `-en.png`, tmavé pozadí `#132339`). Odkaz vede z Projektů na hlavní stránce;
  seznam i každý zápisek patří do sitemapy. Zápisky končí upozorněním, že jde o osobní názor, ne názor
  zaměstnavatele, a nejde o investiční doporučení.
- `hudba/` - skrytý hudební přehrávač (PWA, čte složku s hudbou v telefonu, ovládání z notifikační lišty).
  Odkaz jen nenápadně v patičce hlavní stránky, `noindex` a záměrně **není** v sitemapě.
  Funguje offline: písma má v `hudba/fonts/` (ne z Google Fonts) a `hudba/sw.js` drží všechny soubory v cache.
  Při změně souborů zvyš verzi `CACHE` v `hudba/sw.js` a nový soubor přidej do jeho seznamu `FILES`.
- `kvartaly/best.json` - nejpřesnější nastavení z úplného prohledání (`kvartaly/scripts/search.c`
  + `search_settings.py`, workflow `.github/workflows/optimize-settings.yml`, ~1 h, jednou týdně).
  Výpočet zpětného testu v `search.c` musí odpovídat funkci `backtest` v `kvartaly/index.html`.
- `android/` - stejný přehrávač jako aplikace pro Android (Kotlin, Media3). Obrazovka je WebView s
  `android/web/` (index.html + native.js); `style.css`, `icons.js`, `fonts/` a `icons/` se při sestavení
  kopírují z `hudba/`, takže změna vzhledu na webu se projeví i v aplikaci. Přehrávání a hudbu z telefonu
  (MediaStore) obstarává Kotlin. APK sestavuje `.github/workflows/android.yml` a zveřejňuje ho jako release
  `hudba-apk` (odkaz `…/releases/download/hudba-apk/hudba.apk`). Podpisový klíč je jen v tajných údajích
  GitHubu (`HUDBA_KEYSTORE`, `HUDBA_KEYSTORE_PASSWORD`) - nikdy ho nedávej do repozitáře.
  Lokálně sestavit nejde (chybí Android SDK).
- Obě stránky jsou dvojjazyčné (CZ/EN, sdílený klíč `lang` v localStorage). Statický text
  přes `<span class="cs">…</span><span class="en">…</span>`, v `kvartaly/` dynamický text přes
  `L('česky', 'English')`. Každý nový text přidávej v obou jazycích.
- V textech webu nepoužívej dlouhé pomlčky (en dash U+2013 ani em dash U+2014), ani v rozsazích let a v titulcích; místo nich
  obyčejný spojovník „-“, dvojtečku, čárku nebo jinou formulaci (majitel je nechce, působí jako text od AI).
- Návštěvnost měří Cloudflare Web Analytics (bez cookies): skript `static.cloudflareinsights.com/beacon.min.js`
  těsně před `</body>` na všech veřejných stránkách; na novou stránku přidej stejný řádek jako v `index.html`.
  `hudba/` a `android/` ho záměrně nemají.
- `sitemap.xml` + `robots.txt` pro Google Search Console: novou stránku přidej do sitemapy
  a u změněných stránek aktualizuj `<lastmod>`.

## Logo
- Monogram VK se sdíleným svislým tahem: v horní liště každé stránky jako inline SVG `.logo` (jednobarevné,
  `stroke: currentColor`), samostatně `logo.svg`.
- Ikona: `favicon.svg` (VK v modrém čtverci) + `favicon-32.png`, `favicon-48.png`, `favicon-192.png`,
  `favicon.ico` (16/32/48, pro Google) a `apple-touch-icon.png`; na nové stránce použij stejné `<link>` jako v `index.html`.
  Google ve výsledcích hledání chce ikonu o velikosti násobku 48 px. `hudba/` má vlastní ikonu.

## Písma
- Velké nadpisy stránek (`h1`, např. „Václav Kotvalt“, „Podobné kvartály“): **Newsreader** - `var(--font-heading)`.
- Veškerý ostatní text včetně menu, nadpisů sekcí (`h2`, `h3`) a jména v horní liště: **Montserrat** - `var(--font-text)`.
- Na nových stránkách používej stejné dvě proměnné a stejný odkaz na Google Fonts.
