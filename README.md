# Kontrolný kalkulátor

Jednoduchá responzívna webová aplikácia na výpočet času kontroly.

## Funkcie
- zadanie dostupného pracovného času v hodinách,
- neobmedzené pridávanie a odstraňovanie výrobkov,
- norma v sekundách na kus a počet kusov,
- automatický výpočet času pre každý výrobok,
- súčet kusov, času a zostávajúceho/prekročeného času,
- automatické lokálne uloženie údajov v prehliadači,
- rozhranie prispôsobené mobilu.

## Výpočet
Čas výrobku v hodinách = norma v sekundách × počet kusov ÷ 3600.

## Zverejnenie cez GitHub Pages
1. Prihlás sa na https://github.com
2. Vytvor nový verejný repository, napr. `kontrolny-kalkulator`.
3. Nahraj súbory `index.html` a `manifest.json` do hlavného priečinka repository.
4. Otvor **Settings → Pages**.
5. V časti **Build and deployment** vyber **Deploy from a branch**.
6. Vyber vetvu **main** a priečinok **/(root)**, potom klikni **Save**.
7. Po zverejnení otvor adresu v tvare `https://TVOJE-MENO.github.io/kontrolny-kalkulator/`.

## Pridanie na iPhone
1. Otvor zverejnenú adresu v Safari.
2. Stlač tlačidlo Zdieľať.
3. Vyber **Pridať na plochu**.
4. Potvrď názov a stlač **Pridať**.

## Ukladanie údajov
Údaje sa ukladajú v localStorage konkrétneho prehliadača a zariadenia. Nie sú synchronizované medzi zariadeniami a pri vymazaní dát webovej stránky sa môžu stratiť.
