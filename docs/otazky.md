# Otevřené otázky

1. **Repozitář.** `kzb0011/kam-tecou-zisky-bank` je jiný existující projekt (statický web o bankách, publikovaný na kamtecou.cz přes GitHub Pages). Mám Dominius dát do tohoto repozitáře (podsložky), nebo založit nový repozitář? Doporučuji nový, aby se projekty nemíchaly a nespouštěl se cizí deploy. Zatím pracuji jen ve větvi `claude/cool-dijkstra-bm35s2` a přidávám pouze `docs/`.
2. **Síť.** Do prostředí jsem povolil jen `dominius.cz` a `www.dominius.cz`. Pro fázi 5 (nasazení) bude potřeba povolit i host VEDOS pro SFTP/FTP a testovací subdoménu. Jaký je název hostitele a protokol?
3. **Testovací subdoména.** Existuje už `test.dominius.cz`? Je to samostatná instalace WordPressu (kopie živého webu, např. přes All-in-One WP Migration), nebo ji mám jen připravit?
4. **Export a přístupy.** Pošlete prosím `content/export.xml`, PHP verzi a seznam pluginů ze Site Health. Pro blog bude potřeba Application Password na testovacím webu, ukládá se jen do `.env`.
5. **Firemní údaje.** Potvrďte: obchodní jméno (Digital and online holding s.r.o.), IČO 21826056, DIČ CZ21826056, správná adresa (Jičínská 226/17, 130 00 Praha 3, ne Jihlava), telefon (+420 252 252 913), e-mail info@dominius.cz, otevírací doba (nyní Po–Ne 9–17).
6. **Obslužné oblasti.** Praha 1, Praha 6 a další – doplníte seznam?
7. **GDPR.** Mám napsat vlastní zásady ochrany osobních údajů? Stávající odkaz míří na PDF na neurasynap.com. Kdo je správce údajů?
8. **Kajetánka.** Jde o prodej (13,5 mil. Kč), nebo pronájem? Text říká obojí.
9. **Autor.** Údaje a fotka pro stránku O mně (Bob Harmáček), případně profil na sociálních sítích pro `sameAs`.
10. **Elementor.** Souhlasíte, že nové téma bude bez Elementoru a stávající stránky v něm se převedou do šablon? Plugin zůstane aktivní jen na testu, dokud nebude vše převedeno.
11. **Formulář.** Kam má na testu odcházet e-mail z formuláře (nechat vypnuto, nebo na testovací adresu)? Ponechat reCAPTCHA, nebo nahradit bez-externí ochranou (honeypot)?
