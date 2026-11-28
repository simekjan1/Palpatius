\# Palpatius



Palpatius je jednoduchý, spolehlivý a plně offline systém pro maséry. Vznikl přímo z každodenní masérské praxe a je navržený s důrazem na soukromí, přístupnost, jednoduchost a dlouhodobou stabilitu.



Veškerá uživatelská data jsou ukládána lokálně v prohlížeči. Palpatius nevyžaduje účet, cloudové úložiště ani připojení k internetu.



\## Pro koho je Palpatius určen



Palpatius je určen především:



\* masérům a terapeutům,

\* lidem, kteří chtějí mít svá data plně pod kontrolou,

\* uživatelům, kteří nepotřebují cloud, účty ani online synchronizaci,

\* lidem, kteří ocení jednoduché, přístupné a předvídatelné ovládání.



Palpatius není univerzální podniková platforma ani online služba.



Je to hotový osobní nástroj vytvořený z praxe pro praxi. Primárně slouží svému autorovi, sekundárně je dostupný jako open-source projekt a terciárně může pomoci dalším uživatelům, kterým vyhovuje jeho způsob práce.



\## Klíčové vlastnosti



\* 100% offline provoz,

\* žádné uživatelské účty,

\* žádná cloudová synchronizace,

\* lokální ukládání dat pomocí IndexedDB,

\* pravidelné zálohování prostřednictvím exportu do JSON,

\* vysoký důraz na přístupnost a ovládání klávesnicí,

\* modulární architektura,

\* žádné internetové API ani vzdálené služby,

\* všechny potřebné soubory jsou součástí projektu.



\## Struktura systému



Palpatius je rozdělený na čtyři hlavní pracovní moduly.



\### Masérna



Hlavní pracovní část systému.



Obsahuje:



\* evidenci klientů,

\* historii masáží,

\* klientské poznámky,

\* ceník služeb,

\* správu dárkových poukazů,

\* věrnostní program,

\* propojení se Záznamníkem.



Součástí Masérny jsou také doplňkové nástroje:



\* generátor dárkových poukazů,

\* kalendář,

\* rychlá poznámka,

\* dechové cvičení,

\* tipy pro maséry.



Doplňkové nástroje jsou technicky oddělené, ale z pohledu uživatele patří pod Masérnu.



\### Finanční správce



Jednoduchý účetní a skladový pomocník.



Obsahuje:



\* evidenci příjmů a výdajů,

\* měsíční přehledy,

\* roční přehledy,

\* výpočet výsledné tržby,

\* evidenci skladu,

\* upozornění na nízký stav zásob,

\* jednoduchý rozhodovač pro dvě možnosti.



Pod Finanční správce patří také modul Finanční správce Extra.



\### Finanční správce Extra



Doplňková část Finančního správce.



Umožňuje definovat platební služby a jejich procentní poplatky. Nad daty z běžného Finančního správce následně vypočítává:



\* poplatek platební služby,

\* částku připadající provozovateli služby,

\* skutečný příjem maséra.



Modul zůstává technicky oddělený, aby nezasahoval do stability hlavního Finančního správce.



\### Záznamník



Centrální prostor pro zachycení a organizaci myšlenek.



Umožňuje vytvářet:



\* poznámky,

\* To-Do seznamy a úkoly,

\* události,

\* nápady.



Záznamy lze přiřazovat ke klientům z Masérny.



Nápady lze dále převádět například na:



\* úkol,

\* položku ceníku v Masérně.



Pod Záznamník patří také Knihovna.



\### Knihovna



Jednoduchý archiv textů, článků a dokumentů.



Knihovna zůstává samostatnou technickou částí systému, ale není zobrazena jako hlavní pracovní modul. Otevírá se přímo ze Záznamníku.



\### BranchPad



Samostatný textový editor se stromovou strukturou poznámek.



Umožňuje:



\* vytvářet poznámky a podpoznámky,

\* organizovat rozsáhlé stromové struktury,

\* rychle přepínat mezi jednotlivými texty,

\* upravovat obsah přímo po výběru položky,

\* pracovat s formátem Markdown.



BranchPad slouží jako hlavní pracovní prostředí pro delší texty a dokumenty.



\## Systémové nástroje



Data Manager a Dokumentace nejsou součástí hlavní pracovní navigace. Jsou dostupné prostřednictvím samostatných tlačítek ve všech hlavních modulech.



\### Data Manager



Kontrolní a diagnostický nástroj systému.



Umožňuje:



\* kontrolovat exportované JSON soubory,

\* ověřovat strukturu dat jednotlivých modulů,

\* hledat chybějící nebo poškozené záznamy,

\* kontrolovat stav databází IndexedDB,

\* získat přehled o případných problémech.



Data Manager existuje v jediné centrální verzi a není kopírován do jednotlivých modulů.



\### Dokumentace



Centrální referenční zdroj Palpatia.



Obsahuje:



\* účel a hranice projektu,

\* architekturu a filozofii systému,

\* bezpečnostní model,

\* návody k jednotlivým modulům,

\* technická rozhodnutí,

\* známé nedostatky,

\* historii a kontext vývoje,

\* technickou mapu systému.



Dokumentace je dostupná z každého hlavního modulu. Existuje pouze v jedné centrální verzi, aby zůstala dlouhodobě konzistentní.



\## Navigace



Hlavní navigační lišta obsahuje pouze čtyři nejdůležitější pracovní moduly:



\* Masérna,

\* Finance,

\* Záznamník,

\* BranchPad.



Doplňkové a systémové části jsou dostupné přímo z modulů, ke kterým přirozeně patří.



Tato struktura zkracuje hlavní navigaci, usnadňuje práci s klávesnicí a snižuje množství kroků potřebných k přechodu mezi nejčastěji používanými částmi systému.



\## Rychlý start



1\. Stáhněte nebo rozbalte projekt Palpatius.

2\. Otevřete hlavní soubor `index.html` v moderním webovém prohlížeči.

3\. Klikněte na tlačítko pro vstup do systému.

4\. Začněte pracovat.



Palpatius nevyžaduje instalaci ani přihlášení.



\## Ukládání dat



Data jsou ukládána lokálně pomocí technologie IndexedDB.



Zůstávají v konkrétním prohlížeči a uživatelském profilu, ve kterém byl Palpatius spuštěn.



Doporučuje se pravidelně používat export do JSON. Exportované soubory slouží jako záloha pro případ:



\* poruchy počítače,

\* přeinstalace systému,

\* odstranění dat prohlížeče,

\* poškození uživatelského profilu,

\* přenosu dat na jiné zařízení.



Za bezpečné ukládání záloh odpovídá uživatel.



\## Důležité upozornění k režimu `file://`



Při přímém spuštění systému z disku prostřednictvím protokolu `file://` mohou některé prohlížeče omezovat práci s IndexedDB.



Projevovat se to může zejména ve Finančním správci nebo při propojení mezi jednotlivými moduly.



Nejde nutně o chybu Palpatia, ale o rozdílné chování webových prohlížečů při otevírání lokálních souborů.



\### Možná řešení



Použít webovou verzi projektu:



`https://simekjan1.github.io/Palpatius/`



Nebo použít volitelný Palpatius Server Bundle z vydání projektu.



Lokální server běží pouze na zařízení uživatele prostřednictvím adresy `localhost`. Neodesílá data na internet a nemění offline charakter systému.



\## Další části projektu



K projektu mohou být dostupné také doplňkové balíky nebo samostatné části.



\### Palpatius Server Bundle



Volitelný lokální server určený pro prohlížeče, které omezují IndexedDB v režimu `file://`.



Není nutný, pokud systém funguje správně při přímém otevření souborů nebo prostřednictvím GitHub Pages.



\### Prezentační stránka



Samostatná webová prezentace projektu určená k vysvětlení jeho účelu, vlastností a filozofie.



Není součástí běžné práce s lokálními daty.



\## Přístupnost



Palpatius vznikal s ohledem na uživatele se zrakovým postižením a práci se čtečkou obrazovky NVDA.



Hlavní zásady přístupnosti:



\* ovládání klávesnicí,

\* srozumitelné popisky formulářových prvků,

\* použití atributů `aria-\*`,

\* řízení fokusu u modálních oken,

\* vysoký kontrast,

\* čitelná struktura nadpisů,

\* předvídatelné ovládání.



Přístupnost není doplněk. Je jedním ze základních principů systému.



\## Bezpečnost a soukromí



Palpatius:



\* neodesílá data na vzdálený server,

\* nepoužívá uživatelské účty,

\* nepoužívá externí API,

\* neobsahuje cloudovou synchronizaci,

\* neprovádí automatické vzdálené zálohování.



Veškerá data patří uživateli.



Bezpečnostní zásady projektu jsou podrobněji popsány v souboru `SECURITY.md`.



\## Stav projektu



Palpatius je funkčně dokončený a stabilní systém.



Další vývoj se zaměřuje zejména na:



\* údržbu,

\* opravy,

\* přístupnost,

\* zjednodušování ovládání,

\* drobné optimalizace,

\* aktualizaci dokumentace.



Cílem není neomezené přidávání nových funkcí. Prioritou je dlouhodobá spolehlivost a zachování jednoduchosti.



\## Licence



Projekt je šířen pod licencí Apache License 2.0.



Podmínky licence jsou uvedeny v souboru `LICENSE`.



---



\## Palpatius



\*\*Vytvořen z praxe. Ověřen životem. Sdílen dobrovolně.\*\*



