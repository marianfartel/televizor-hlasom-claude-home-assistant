# Prompt pre AI: rozbehni ovládanie mojej telky

Skopírujte text nižšie, doplňte hranaté zátvorky a vložte ho do AI asistenta.

- **Najlepšie** to ide s asistentom, ktorý má prístup k vášmu Home Assistantu (konektor MCP, Claude Code a podobne) –
  ten skripty sám vytvorí, vyskúša a opraví.
- **Bez prístupu** to ide tiež, len pomalšie: asistent vám bude dávať príkazy a skripty na vloženie a vy mu budete
  kopírovať späť, čo sa stalo.

Rátajte s tým, že to nie je na desať minút. Jedna aplikácia zaberie večer ladenia.

---

```text
Chcem ovládať svoj televízor s Android TV hlasom a textom cez teba a Home Assistant.
Postup a poučenia sú v návode https://github.com/marianfartel/televizor-hlasom-claude-home-assistant
– ak vieš otvárať web, najprv si ho celý prečítaj (aj súbor priklady/zavri_menu.yaml) a drž sa ho.

MOJA VÝBAVA
- Home Assistant: [verzia; či k nemu máš prístup a ako – konektor MCP / nemáš]
- Televízor alebo prehrávač: [značka a model, napr. NVIDIA Shield, Sony s Android TV, Chromecast s Google TV]
- Aplikácia, ktorou začneme: [jedna, napr. aplikácia môjho poskytovateľa televízie]
- Ďalšie aplikácie neskôr: [...]
- Čo chcem vedieť povedať: [napr. „zapni telku“, „prepni na ...“, „čo hrá“, „pretoč o 5 minút“, „pusti ...“]

AKO MÁŠ PRACOVAŤ
1. Najprv zisti stav a nič nemeň: je televízor v Home Assistante cez integráciu Android Debug Bridge?
   Ak nie, preveď ma zapnutím vývojárskeho režimu a ladenia cez sieť a pridaním integrácie.
2. Vyskúšaj jeden neškodný príkaz cez androidtv.adb_command (napr. zisti, ktorá aplikácia je v popredí)
   a ukáž mi, čo vrátil.
3. Zmapuj prvú aplikáciu: aké má obrazovky, čo robí ktoré tlačidlo, kde je výber po spustení, čo sa dá
   prečítať (dumpsys activity, uiautomator dump, dumpsys media_session, snímka obrazovky). Mapu zapíš do súboru,
   aby ju mal aj ďalší rozhovor.
4. Až potom píš skripty. Jeden skript = jedna vec, ktorú chcem (prepni kanál, čo hrá, pretoč), nie jedno tlačidlo.
5. Každý skript:
   - pred stlačením zistí stav a po stlačení ho overí – žiadne pevné postupnosti tlačidiel naslepo;
   - vráti krátku odpoveď, čo sa stalo, a povie, či je to overené alebo iba predpoklad;
   - odpovie do 10 sekúnd; ak práca trvá dlhšie, odpovie hneď a dokončí ju na pozadí;
   - má popis napísaný ako návod pre AI: kedy ho použiť, aké má polia, ako dlho trvá, čo vráti, čo nerobiť.
6. Údaje (program, katalóg, hľadanie) ber z verejného webu alebo oficiálneho API poskytovateľa, nie klikaním
   na telke. Rešpektuj robots.txt a podmienky služby.
7. Každú novú pascu hneď dopíš do mapy aj do popisu skriptu.

PRAVIDLÁ
- Pred každou zmenou napíš, čo ideš spraviť, a počkaj na môj súhlas. Pred zmenou existujúceho skriptu si ulož
  jeho pôvodnú verziu.
- Neskúšaj nič, keď telku niekto pozerá, pokiaľ ti to výslovne nepovolím.
- Nemeň nič mimo televízora – žiadne iné zariadenia ani nastavenia Home Assistanta.
- Heslá a kľúče API odo mňa nepýtaj do rozhovoru; povedz mi, kam ich mám sám vložiť (secrets.yaml).
- Neobchádzaj ochranu obsahu ani platené služby. Ovládame iba to, čo by som stlačil ovládačom.
- Keď niečo nevieš alebo si to neoveril, povedz to. Nehádaj názvy príkazov – najprv zisti, potom rob.
- Ak k Home Assistantu prístup nemáš: dávaj mi po jednom kroku presný text na vloženie (Nástroje pre vývojárov
  → Akcie, alebo YAML skriptu) a povedz, čo ti mám skopírovať späť.

Začni bodom 1 a povedz mi, čo si zistil.
```

---

Keď prvý skript funguje, pokračujte rovnako: povedzte asistentovi, čo nevyšlo, nechajte to opraviť a zapísať.
