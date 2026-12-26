# Televízor s Android TV ovládaný hlasom: Claude + Home Assistant

<img src="telka-ktora-pocuva.png" alt="Telka, ktorá počúva: hlas → AI asistent → skripty v Home Assistante → telka" width="420">

Poviem do telefónu „pusti včerajšie Televízne noviny“, „pretoč o päť minút dopredu“ alebo „čo to teraz hrá?“
a televízor to spraví. Bez nového hardvéru: stačí Home Assistant, televízor alebo prehrávač s Android TV a AI asistent,
ktorý vie volať skripty Home Assistanta.

Postup platí pre Android TV všeobecne. Ja ho mám na prehrávači NVIDIA Shield, preto sa v texte a v ukážke
spomína Shield.

**Kto to spravil:** všetky skripty naprogramoval a odladil Claude (AI asistent od Anthropic) priamo v mojom
Home Assistante. Môj bol iba nápad a hovoril som mu, čo nefunguje. Aj tento návod napísal on.

Toto nie je hotový balík na inštaláciu. Je to **opis postupu a poučení**, ktoré vznikli za pár dní ladenia
v rozhovoroch s Claudom (december 2026). Skripty sú šité na moje aplikácie a moju telku, ale postup sa dá
zopakovať s inými.

## Čo to vie

- **Živé vysielanie** (Sweet TV): zapnúť telku, prepnúť kanál (číslo si asistent nájde v zozname kanálov podľa názvu), povedať, čo hrá.
- **Archív**: nájsť reláciu v programe a pustiť ju spätne („minulonedeľné Nové bývanie“), pustiť od začiatku, pretáčať,
  preskočiť reklamu („pretoč reklamu“) alebo ju nechať preskakovať automaticky.
- **Program**: „čo dávajú večer na Markíze“, „kedy ide tento film“, tipy podľa žánru kanála.
- **Filmy s hercom**: „vyhľadaj filmy s Bruceom Willisom“ – asistent povie, čo sa z nich dá pustiť v televízii, na Voyo a na SkyShowtime.
- **Voyo, SkyShowtime, YouTube, Kodi**: nájsť titul, pustiť film alebo konkrétny diel, pretočiť, zistiť pozíciu,
  v Kodi prepnúť zvukovú stopu a titulky.
- **Samotný Shield**: hlasitosť, tlačidlá ovládača, otvorenie aplikácie, časovač vypnutia, stav.
- **Svetlá pri telke**: zapnú sa a zhasnú s televízorom.

## Ako je to poskladané

```
hlas / text
   │
   ▼
AI asistent (Claude v mobile alebo v počítači; cez Assist aj Gemini, Grok, GPT)
   │   volá nástroje cez MCP
   ▼
Home Assistant – integrácia „MCP Server“
   │   skripty: jeden skript = jedna vec, ktorú človek chce
   ▼
integrácia „Android Debug Bridge“  ──►  Shield: stlačenia tlačidiel, spúšťanie aplikácií, čítanie stavu
integrácia „Kodi“                  ──►  Kodi: presné príkazy bez stláčania
verejný web poskytovateľa          ──►  program a katalóg (hľadanie bez klikania na telke)
```

Asistent nikdy nestláča tlačidlá sám. Vyberie skript, pošle mu pár údajov (kanál, názov, sekundy)
a dostane späť krátku odpoveď, čo sa stalo.

## Čo treba mať

- Home Assistant s prístupom zvonka cez HTTPS (ja používam Home Assistant Cloud).
- Android TV / Shield so zapnutým **ladením cez sieť** (Nastavenia → Možnosti pre vývojárov).
- V Home Assistante integrácie **Android Debug Bridge** a **MCP Server**; pre Kodi aj integráciu **Kodi**.
- AI asistenta, ktorému sa dá pridať vlastný konektor MCP (Claude: Nastavenia → Konektory → vlastný konektor,
  adresa `https://<váš Home Assistant>/api/mcp`, prihlásenie účtom Home Assistanta).
- Pre hľadanie na YouTube vlastný kľúč YouTube Data API (uložený v `secrets.yaml`, nikdy nie v skripte).

### Ako zapnúť vývojársky režim na Shielde / Android TV

Možnosti pre vývojárov sú v televízore skryté, kým ich neodomknete:

1. Otvorte **Nastavenia → Predvoľby zariadenia → Informácie** (na Google TV: Nastavenia → Systém → Informácie).
2. Zíďte na riadok **Zostava** (podľa verzie aj „Číslo zostavy“, „Zostava Android TV OS“ alebo „Build“)
   a stlačte na ňom OK **sedemkrát za sebou**. Ukáže sa hlásenie, že ste vývojár.
3. Vráťte sa o krok späť. V Predvoľbách zariadenia (na Google TV v časti Systém) pribudla položka
   **Možnosti pre vývojárov**.
4. V nej zapnite **Ladenie cez sieť** (Network debugging). Na Shielde je to samostatný prepínač; na iných
   televízoroch sa môže volať „Ladenie cez USB“ alebo „Bezdrôtové ladenie“.
5. Pri prvom pripojení z Home Assistanta vyskočí na telke okno „Povoliť ladenie?“ – zaškrtnite
   „Vždy povoliť z tohto počítača“ a potvrďte. Bez toho sa pripojenie po reštarte znova opýta.

Televízoru sa oplatí dať v routeri stálu adresu, inak ho Home Assistant po čase nenájde.

## Postup v skratke

1. **Pripojiť televízor.** Zapnúť vývojársky režim a ladenie cez sieť (postup vyššie), v Home Assistante pridať
   Android Debug Bridge s adresou televízora a na telke potvrdiť okno s povolením. Vznikne entita `media_player.…`.
2. **Prvý príkaz.** Akcia `androidtv.adb_command` s príkazom `input keyevent KEYCODE_DPAD_RIGHT` stlačí šípku.
   Príkaz je obyčajný shell – dá sa v ňom čítať stav, čakať, rozhodovať sa.
3. **Pripojiť asistenta.** Pridať integráciu MCP Server a v asistentovi konektor. Skúška: nech asistent povie stav
   jednej entity.
4. **Zmapovať aplikáciu.** S asistentom prejsť obrazovky aplikácie: čo robí ktoré tlačidlo, kde je výber po
   spustení, čo sa dá prečítať. Výsledok zapísať do súboru – ja ho volám „mapa aplikácie“.
5. **Napísať skripty** podľa mapy, vyskúšať ich na telke, opraviť. Každú novú pascu hneď dopísať do mapy
   aj do popisu skriptu.

## Čo sa osvedčilo

### 1. Skript na úmysel, nie na tlačidlo

„Prepni kanál“, „pusti z archívu“, „čo hrá“, „pretoč“. Keď asistent skladá postup z jednotlivých stlačení,
je to pomalé a nespoľahlivé – každé volanie trvá sekundu a asistent nevidí obrazovku.

### 2. Popis skriptu je návod pre asistenta

Hlasový chat v mobile nevidí nič iné než názvy a popisy skriptov. Do popisu preto píšem: kedy skript použiť
(aj slovami, akými to poviem), aké má polia, ako dlho trvá, čo vráti a **čo nerobiť**. Príklad z praxe: kým
v popise nebolo „menu nezatváraj tlačidlom Späť“, chat to skúšal dve minúty.

### 3. Odpoveď do desiatich sekúnd

Hlasový chat čaká na jeden nástroj približne 10 sekúnd. Skript, ktorý trvá minútu (pustenie dielu seriálu),
preto odpovie hneď („púšťam, znova nevolaj“), prácu dokončí na pozadí a výsledok sa dá zistiť druhým
rýchlym skriptom.

### 4. Nič naslepo: sonda → jedno stlačenie → sonda

Najväčší zdroj chýb bola pevná postupnosť tlačidiel. Aplikácia si pamätá, kde bol výber, vyskočí reklama,
niekto medzitým listoval ovládačom – a postupnosť skončí inde. Lepšie je pred každým stlačením zistiť stav:

| Spôsob | Rýchlosť | Na čo je |
|---|---|---|
| `dumpsys activity <balík>` | ~0,5 s | ktoré časti obrazovky sú viditeľné a kde je výber |
| `uiautomator dump` | 2–3 s | texty na obrazovke; počas videa na celej obrazovke nevráti nič |
| `dumpsys media_session` | ~0,5 s | pozícia a názov, ak ich aplikácia hlási (YouTube, SkyShowtime áno) |
| `screencap` | 1–3 s | keď nič iné nejde; chránené video je na snímke čierne, ovládacie prvky vidno |
| `dumpsys audio` | ~0,3 s | či aplikácia naozaj hrá zvuk (overenie pri čiernom obraze) |

Celý príklad je v [priklady/zavri_menu.yaml](priklady/zavri_menu.yaml).

### 5. Viac stlačení v jednom príkaze, ale krátko

Každé volanie ADB má asi sekundu réžie, takže tlačidlá s pauzami idú spolu v jednom shell príkaze.
Jeden príkaz však nesmie trvať dlhšie než približne 9 sekúnd, inak spojenie vyprší.

### 6. Údaje z webu, nie z obrazovky

Program a katalógy má poskytovateľ na verejnom webe. Skript si reláciu nájde tam (deň, poradie v programe,
adresa titulu) a na telke už iba rýchlo prejde na známe miesto alebo otvorí priamy odkaz
(`am start -a android.intent.action.VIEW -d <adresa> <balík>`). Hľadanie tak trvá sekundu namiesto minúty.
Rešpektujte pravidlá webu (robots.txt) a kde existuje oficiálne API, použite ho.

### 7. Skript povie, či si je istý

Odpovede majú pole typu `overene: true/false` a `cela_obrazovka: true/false`. Keď skript niečo iba
predpokladá (napríklad kanál po rýchlom prepnutí), povie to a asistent to má povedať aj mne.

### 8. Zámok, aby sa dva chaty nebili

Pomocník `input_text` drží „kto práve ovláda telku a dokedy“. Každý skript, ktorý stláča tlačidlá, najprv
počká, kým je voľno, zamkne a na konci odomkne. Zámok má čas vypršania, aby ho spadnutý skript nenechal
visieť.

### 9. Zobudiť zo šetriča

Shield po pár minútach zapne šetrič obrazovky a prvé stlačenie ho iba zobudí. Skripty preto na začiatku
skontrolujú `dumpsys power` a ak treba, pošlú `KEYCODE_WAKEUP`.

### 10. Pamäť mimo rozhovoru

Rozhovor s asistentom sa skončí a nový nevie nič. Čo má vedieť každý ďalší, je na troch miestach:
v popisoch skriptov (vidí ich každý asistent), v mape aplikácie a v súbore s pravidlami, ktorý asistent
číta na začiatku. Pravidlo: nový poznatok sa zapíše hneď, nie „potom“.

### 11. Záloha a skúšanie

Pred každou zmenou skriptu si asistent uloží jeho pôvodnú verziu. Nové veci skúša, keď telku nikto nepozerá,
alebo s výslovným súhlasom – skúšanie prepína kanály a zmenšuje obraz.

### 12. Najprv zistiť, ako to robí človek ovládačom

Sweet TV počas reklamy v archíve pretáčanie zablokuje. Ovládačom to ide takto: prepnúť na predošlú reláciu a späť.
Po novom otvorení relácie je minútu voľné pretáčanie a na lište vidno žlté úseky reklám. Prvá verzia skriptu robila
to isté a trvala asi 40 sekúnd. Potom sa ukázalo, že stačí v zozname relácií znova otvoriť tú, čo práve hrá.
Skript si z lišty prečíta, kde sa žltý úsek končí, otvorí reláciu nanovo a ťukne na časovú os presne tam, kde sa
reklama končí. Nemá žiadne pevné časy, každá relácia má reklamy inde. Trvá to asi 11 až 13 sekúnd, preto odpovie
hneď a pracuje na pozadí (bod 3).

Čo sa pri tom ukázalo:

- Polohu aj reklamy stačí čítať z jedného riadku pixelov lišty: biela je odohrané, žltá reklama. Lišta sa medzi
  snímkami posúva o pár pixelov, preto sa všetko meria od jej začiatku.
- Na časovú os sa dá ťuknúť príkazom `input tap`. Jeden skok nahradí desiatky stlačení a trafí na 4 až 8 sekúnd
  presne. Ťukať iba vtedy, keď je lišta overene na obrazovke, inak sa trafí niečo iné.
- Lišta je pri nábehu a miznutí skreslená. Platí až vtedy, keď dve snímky po sebe ukážu to isté.
- Prvý `screencap` v príkaze sa občas zasekne – dať mu časový limit a opakovať.
- Šípky poslané naraz v jednom `input keyevent` sa pri pohybe po lište strácajú. Jedna šípka na volanie
  a po nej overiť, kde je výber.
- Príkaz dlhší než približne 9 sekúnd Home Assistant zahodí, hoci na zariadení dobehne. Dlhý krok treba rozdeliť
  na krátke a stav si medzi nimi odkladať do súboru na zariadení.
- Relácia sa po novom otvorení raz pustí od začiatku a raz pokračuje. Nepredpokladať, zmerať.

**Automaticky, bez povelu**

Reklama v archíve sa dá spoznať aj bez stlačenia tlačidla: aplikácia počas nej zablokuje časovú os a vidno to
vo výpise `dumpsys activity`, aj keď je lišta skrytá. Automatizácia v Home Assistante sa preto každé 3 sekundy pozrie,
či reklama beží. Keď ju uvidí dvakrát po sebe, spustí ten istý skript ako povel „pretoč reklamu“. V skúškach bola
relácia späť asi do 15 sekúnd od zachytenia reklamy, s dlhými ukážkami asi do minúty.

Čo sa pri tom osvedčilo:

- Vypínač v Home Assistante, ktorý sa dá prepnúť aj hlasom.
- Naživo, pri pauze, v zozname kanálov a keď telku ovláda iný skript, automatizácia nerobí nič.
- Každú reklamu skúsi najviac trikrát. Keď to nevyjde, relácia sa neotvára dookola.
- Relácia, ktorej prvá reklama začína do 25 sekúnd po začiatku, voľné pretáčanie niekedy nedostane. Skript ju
  otvorí nanovo, iba keď sa v nej predtým dalo pretáčať.
- Overiť, či kontrola nebrzdí obraz: počas merania nevypadla ani jedna z 1 382 snímok.

**Ukážky pred reklamou a po nej**

Upútavky na iné programy aplikácia na lište žltou neoznačí, takže po preskočení reklamy ešte niekoľko minút bežali.
Pomohol nápad z diskusie: sledovať logo v rohu. Namiesto loga stanice sa lepšie osvedčil **vekový znak** (7, 12, 15),
lebo upútavky majú iný znak alebo žiadny. Pri starých filmoch 4:3 bez znaku poslúžia čierne pásy na bokoch.

- Znak sa skript naučí sám asi za 45 sekúnd filmu: porovnáva snímky rohu obrazovky a nechá si iba body, ktoré ostali
  červené na všetkých. Naučené znaky si pamätá.
- Keď znak zmizne a na lište sa blíži žltý úsek, preskakovať sa začne už od upútaviek.
- Po reklame skript skáče po 30 sekundách dopredu, kým znak znova neuvidí, a tam zastane. Hľadá najviac 9 minút,
  inak sa vráti na pôvodné miesto.
- Presnosť nie je všetko. Staršia verzia po nájdení filmu ešte skákala späť, aby trafila presný začiatok, a pri
  pozeraní to rušilo. Radšej prísť najviac o pol minúty filmu.
- Dĺžku ukážok si skript zapamätá. V ďalšom bloku toho istého filmu skočí rovno blízko konca.
- Hľadanie beží na pozadí priamo na zariadení a Home Assistant iba čaká na výsledok. Jeden skok tak trvá asi
  3,5 sekundy namiesto desiatich.

V skúške na JOJ zmizlo asi 9 minút reklám a ukážok približne za minútu, ďalší blok toho istého filmu asi za 35 sekúnd.
Na Markíze bola takmer 9-minútová reklama preč za 13 sekúnd.

### 13. Čakať na obrazovku, nie na hodiny

Prvé verzie skriptov mali medzi krokmi pevné pauzy: otvor aplikáciu, počkaj 8 sekúnd, stlač OK, počkaj 6 sekúnd.
Pauza musí stačiť aj v najhoršom prípade, takže sa zbytočne čaká skoro vždy. Teraz sa skript opakovane
pozerá, či sa žiadaná obrazovka už ukázala, a hneď pokračuje.

| Čo sa púšťa | Predtým | Teraz |
|---|---|---|
| Relácia z archívu Sweet TV | 60 až 85 s | 19 až 37 s |
| Diel seriálu na Voyo, aplikácia je vypnutá | asi 74 s | asi 25 s |
| Diel seriálu na Voyo, aplikácia už beží | nemerané | 9 až 19 s |
| Film na Voyo, aplikácia už beží | nemerané | 7 až 9 s |

Čo pomohlo:

- Obrazovku stačí spoznať podľa niekoľkých bodov snímky, napríklad podľa farby vybraného tlačidla. Jedna snímka
  trvá na zariadení asi 0,3 sekundy.
- V zoznamoch a mriežkach dielov sa stlačenia dajú poslať naraz v jednom `input keyevent`: 13 stlačení za 1,5 sekundy.
  Na lište prehrávača v Sweet TV sa takto strácajú (bod 12), preto to treba v každej aplikácii vyskúšať.
- Pred potvrdením overiť, čo je naozaj vybrané: v Sweet TV podľa času relácie, vo Voyo podľa rámika okolo dielu.
- Opatrný a pomalý postup nechať iba tam, kde je potrebný. Diel uložený tesne pred koncom skript spozná podľa pásika
  na dlaždici; iba vtedy ho najprv pozastaví a prečíta čas.
- Keď sa obrazovka nerozpozná, skript má záložný postup s pevnými pauzami.

## Pasce jednotlivých aplikácií

Platí pre verzie z decembra 2026; po aktualizácii aplikácie sa môžu zmeniť.

**Sweet TV**
- Na celej obrazovke naživo šípka hore/dole prepína kanál; v archíve šípka dole otvára lištu.
- Tlačidlo Späť na obrazovke so zoznamom kanálov vyjde z aplikácie.
- Názov relácie a čas sú na lište iba ako obrázok. Pozícia v relácii sa preto počíta z programu.
- Archív ukazuje relácie, ktoré v daný deň *začínajú*; program na webe je podľa UTC – pri počítaní poradia pozor na polnoc.
- Stanice vysielajú s meškaním oproti programu (jedna aj dve minúty) – skript má tabuľku a po pustení z archívu pretočí.
- Počas reklamy v archíve je pretáčanie zablokované; po novom otvorení relácie je 60 sekúnd voľné a reklamy
  sú na lište žlté úseky.
- Voľných 60 sekúnd sa novým otvorením relácie neobnoví, kým neuplynú tie predošlé.
- V zozname relácií OK na dni, ktorý je už zvolený, nič nenačíta; treba prejsť šípkou doprava na relácie.
- Naživo sa reklama preskočiť nedá – skript to povie a nič nestlačí.

**Voyo**
- Obraz je na snímke čierny a aplikácia nehlási pozíciu. Čas sa číta z panela prehrávača porovnaním číslic
  so vzormi, že hrá, sa overuje zvukom.
- Priamy odkaz otvorí detail titulu, nie konkrétny diel – diel sa vyberá v mriežke.
- Po konci dielu sám pustí ďalší; diel uložený tesne pred koncom preskočí hneď.
- Pri mnohých stlačeniach za sebou zrýchli krok pretáčania – pretáča sa v malých dávkach s pauzou.

**SkyShowtime**
- Priamy odkaz na film aj diel funguje. Pred ním sa môže ukázať výber profilu – skript ho spozná zo snímky.
- Pozíciu hlási cez media session; pretáčanie ide po 10 sekundách.

**YouTube**
- Hľadanie cez YouTube Data API, pustenie priamym odkazom na video. Pozícia presne na sekundu.

**Kodi**
- Ovláda sa cez JSON-RPC (integrácia Kodi), nie tlačidlami: presná pozícia, pretáčanie, zvukové stopy, titulky.
- Kým je na telke otvorené dialógové okno, Kodi na príkazy neodpovedá. Okno sa dá spoznať zo snímky obrazovky.
- Pred každým krokom vie Kodi ukázať na telke krátku bublinu („Pretáčam o 10 s“) – vidno, čo asistent robí.

## Bezpečnosť

- Ladenie cez sieť znamená, že televízor ovláda každý, kto je v domácej sieti a má povolenie. Nechajte ho len
  v sieti, ktorej veríte.
- Konektor MCP s účtom správcu dáva asistentovi celý Home Assistant. Rozmyslite si, čo ktorému asistentovi
  sprístupníte. Pre asistenta, ktorý má iba ovládať, stačí bežný účet a adresa `/api/mcp/assist` – vidí len entity
  sprístupnené hlasovému asistentovi.
- Home Assistant nové entity prehrávačov sprístupní hlasovému asistentovi sám. Po pridaní novej entity
  skontrolujte, čo je sprístupnené.
- Kľúče a heslá patria do `secrets.yaml`, nie do skriptov ani do rozhovoru.

## Obmedzenia

- Skripty sú krehké voči zmenám aplikácií: nové rozloženie obrazovky znamená novú mapu.
- Súradnice pri čítaní zo snímky platia pre rozlíšenie 1920×1080.
- „Čo hrá“ na živom vysielaní trvá asi 9 sekúnd a na chvíľu zmenší obraz – názov kanála sa inak prečítať nedá.
- Chránené video sa nedá vidieť, iba ovládacie prvky okolo neho.
- Preskočenie reklamy je overené na dvoch staniciach (Markíza a JOJ); na iných sa môže lišta správať inak.
  Upútavky sa preskočia, iba keď má film vekový znak alebo čierne pásy 4:3. Z filmu môže ujsť najviac asi pol minúty.

## Ako začať s vlastnou telkou

V súbore [PROMPT.md](PROMPT.md) je hotový text na vloženie do AI asistenta. Doplníte svoju telku a aplikáciu
a asistent s vami prejde celý postup: pripojenie, zmapovanie aplikácie, prvé skripty.

Najlepšie to ide s asistentom, ktorý má prístup k vášmu Home Assistantu (ja som použil Claude Code s pripojeným
Home Assistantom). Potom už len ladiť: povedať, čo nevyšlo, nechať to opraviť a zapísať.
