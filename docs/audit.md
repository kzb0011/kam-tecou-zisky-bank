# Audit webu dominius.cz

Datum: 2026-12-01. Jen čtení (GET) veřejných adres. Na živém webu se nic nezměnilo.
Zdroj: HTML stránek, `/wp-json/`, `robots.txt`, sitemap. Export `content/export.xml` zatím není k dispozici.

## 1. Technologie
| Položka | Zjištění |
|---|---|
| WordPress | 7.1.5 (meta generator, `/readme.html` je veřejně dostupný) |
| Elementor | 4.3.5 (free) |
| Téma | Astra (rodičovské téma, child theme nezjištěn) |
| PHP | **Nezjistitelné zvenku** (žádná hlavička X-Powered-By). Ověří se ve Site Health nebo ve VEDOS administraci |
| Server | Apache; cache-control max-age=300 |
| Aktivní pluginy (podle načtených assetů a REST namespaces) | Elementor, Essential Addons for Elementor Lite, Header Footer Elementor, WPForms Lite (formulář 748), Complianz GDPR, Rank Math SEO, Wordfence, All-in-One WP Migration (`ai1wm/v1`), Elementor AI/One, `elementor-mcp-composer`, `mcp`, `wp-abilities` |
| Externí zdroje | Google Fonts, Google reCAPTCHA, odkaz na PDF na neurasynap.com (viz problémy) |
| Časová zóna | Europe/Prague. Název webu "dominius", popis prázdný |

Úplný seznam pluginů a verzí je vidět až v administraci (Pluginy). Z venku jsem viděl jen to, co se načítá do stránek.

## 2. Stránky a struktura
Rank Math sitemap (`/sitemap_index.xml`) obsahuje jen `page-sitemap.xml` a `elementor-hf-sitemap.xml`. Příspěvky (blog) neexistují, `/wp-json/wp/v2/posts` vrací prázdný seznam.

| ID | URL | Title | H1 | Poznámka |
|---|---|---|---|---|
| 35 | `/` | Dominius - realitní kancelář | **chybí** (jen H2/H3) | Úvod: hero, služby, sekce Nabídka, kontakt, formulář |
| 984 | `/proc-prodavat-s-nami/` | Prodejte svou nemovitost s námi | chybí | Bezplatný odhad, 4 benefity, reference, formulář |
| 1385 | `/jilove-u-prahy/` | jilove-u-prahy - dominius | chybí | Detail: chata 4+1, 55 m², pozemek 808 m², 2 999 000 Kč |
| 2588 | `/kajetanka/` | kajetanka - dominius | chybí | Detail: byt 3+1, 90 m², Praha 6 Břevnov, 13 500 000 Kč |
| 2766 | `/zasady-cookies-eu/` | Zásady cookies (EU) - dominius | ano | Generováno Complianz |

Chybí: samostatný výpis nemovitostí (je jen kotva `#nabidka` na úvodu), O mně / autor (je kotva `#o-nas`), Blog, samostatný Kontakt (kotva `#kontakt`).

## 3. Menu
Kotvy a stránky: Nabídka realit (`#nabidka`), O nás (`#o-nas`), Proč prodávat s námi (`/proc-prodavat-s-nami`), Kontakt (`#kontakt`). Patička odkazuje na `/zasady-cookies-eu/`. Menu spravuje Header Footer Elementor.

## 4. Nemovitosti
Výpis je jen sekce na úvodní stránce (dvě karty s názvem, plochou, lokalitou a cenou, tlačítko Detail). Nejde o vlastní typ příspěvku, jsou to obyčejné stránky v Elementoru. Strukturovaná data (cena, dispozice, plocha) nejsou v poli ani ve schématu, jen ve vizuálních widgetech.

| Nemovitost | Dispozice | Plocha | Cena | Lokalita |
|---|---|---|---|---|
| Chata | 4+1 | 55 m², pozemek 808 m² | 2 999 000 Kč | Jílové u Prahy |
| Byt | 3+1 | 90 m², balkón 2 m² | 13 500 000 Kč | Praha 6 – Břevnov, Nad Kajetánkou |

Každý detail má 9 obrázků, všechny s alt textem (jejich kvalitu jsem nehodnotil). Mapa "Kde se nachází" je na detailech.

## 5. Formuláře
Jediný formulář: WPForms Lite č. 748 (úvod i stránka Proč prodávat). Pole: jméno/kontakt, telefon (povinné), jeden checkbox GDPR souhlasu (povinný), reCAPTCHA. Skrytá pole: page_title, page_url, url_referer, page_id. Odesílá přes AJAX na `/`. Kam jde e-mail s odpovědí (CRM, e-mail), z venku nezjistím.

## 6. Meta data a SEO
- Rank Math: title, description, canonical, robots (`index, follow, max-snippet:-1, max-image-preview:large`), Open Graph (cs_CZ, og:image 833×625), Twitter card. Google site verification přítomen.
- JSON-LD (Rank Math): Place, RealEstateAgent+Organization, WebSite+SearchAction, WebPage/AboutPage, Person, BreadcrumbList, Article na podstránkách. Chybí RealEstateListing/Offer, FAQPage.
- `robots.txt`: povoluje vše kromě `/wp-admin/`, nezakazuje AI crawlery. Sitemap: `/sitemap_index.xml`.
- `llms.txt`: neexistuje (404).
- Jazyk stránky cs, obsah česky.

## 7. Zjištěné problémy
1. **Schema.org e-mail je chybný**: `"email":"robert-reality"` místo info@dominius.cz.
2. **Schema.org adresa je protichůdná**: ulice Jičínská 226/17, PSČ 130 00 (Praha 3), ale `addressLocality` je "Jihlava" a region "Praha 3".
3. **Organizace ve schématu** je "Digital and online holding s.r.o." (IČO 21826056, DIČ CZ21826056), značka Dominius není uvedena jako name. Telefon v schématu je bez formátu (`252252913`).
4. **Odkaz na GDPR souhlas míří na cizí doménu** `neurasynap.com` (PDF Zásady ochrany osobních údajů). Je to jiný subjekt než Dominius. Potřebuje vlastní zásady.
5. Zásady cookies zmiňují Mixpanel, Google Fonts a reCAPTCHA. Je potřeba ověřit, co se skutečně načítá před souhlasem (Google Fonts a reCAPTCHA se načítají z google.com/gstatic.com).
6. Chybí H1 na úvodu a detailech, titulky detailů jsou ve tvaru slugu ("kajetanka - dominius").
7. Detail Kajetánka je nadepsán "Prodej bytu", ale text říká "nabízíme k pronájmu" a "Poplatky" (nesoulad prodej/pronájem). Chyba "místnost" a jednotné číslo "2 m²" balkon vypadá nezvykle, ověřit.
8. Úvod obsahuje překlep "Vaše jistota v relitách".
9. Elementor generuje velké HTML (úvod ≈ 250 kB), výpis je v HTML (ne přes JS), ale s hodně obalovými prvky.
10. Autor příspěvků je zobrazen jako "dominius" (uživatel `robert-reality`), ne jako Bob Harmáček.
11. REST API vystavuje namespaces `mcp`, `elementor-mcp-composer`, `wp-abilities`. Endpoint `/wp/v2/users` je správně chráněn (401).
12. `/readme.html` zveřejňuje verzi WordPressu (nízké riziko, doporučuji skrýt).
13. Sitemap neobsahuje budoucí blog ani nemovitosti jako samostatný typ.

## 8. Co chybí k auditu
- `content/export.xml` (WXR export) pro úplný seznam stránek, konceptů a médií.
- Přístup do administrace (nebo výpis Site Health) pro PHP verzi a přesný seznam pluginů. Hesla sem nepatří, stačí screenshot nebo text.
