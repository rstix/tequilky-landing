# futsal-tequilky.cz

Web ženského futsalového týmu **Tequilky Slavia Malé Hoštice** (1. futsalová liga žen).
Běží na <https://futsal-tequilky.cz>.

Je to jedna statická stránka: čisté HTML a CSS, kousek JavaScriptu přímo v `index.html`,
žádný build, žádné závislosti. Výsledky a tabulku si web během sezony doplňuje sám
(viz [Výsledky a tabulka](#výsledky-a-tabulka-automaticky)).

## Co je kde

| Soubor | K čemu je |
|---|---|
| `index.html` | Celý obsah webu: sekce Zápasy, Tabulka, O nás, Úspěchy, Reprezentace, Tým, Galerie, Nábor, Podpora, Kontakt |
| `styles.css` | Veškerý vzhled |
| `img/` | Znak (`crest.png`/`.webp`), fotka v úvodu (`team-hero.jpg`), galerie (`galerie/`) |
| `favicon.svg`, `apple-touch-icon.png` | Ikona v prohlížeči a na ploše telefonu |
| `CNAME` | Doména pro GitHub Pages (`futsal-tequilky.cz`). Nemazat |
| `data/season.json` | Rozpis zápasů sezony s výsledky; z něj se generuje rozpis na webu |
| `scripts/update_results.py` | Stahuje výsledky a tabulku z 2lz.futsalliga.cz |
| `scripts/make_schedule.py` | Z rozpisu zápasů vygeneruje časy automatických běhů do `deploy.yml` |
| `.github/workflows/deploy.yml` | Nasazení webu a pravidelná aktualizace výsledků |

Složky `data/`, `scripts/` a `.github/` ani tohle README se na web nenahrávají.

## Jak udělat změnu

1. Uprav `index.html` nebo `styles.css`.
2. Podívej se na to lokálně:

   ```bash
   python3 -m http.server 8000
   ```

   a otevři <http://localhost:8000>.
3. Commitni a pushni do `main`. GitHub Actions web do minuty nasadí.

Průběh nasazení je v záložce **Actions** na GitHubu (workflow „Deploy to GitHub Pages“).
Workflow jde spustit i ručně: Actions → Deploy to GitHub Pages → Run workflow, nebo

```bash
gh workflow run "Deploy to GitHub Pages" --repo rstix/tequilky-landing
```

Ruční spuštění nejdřív stáhne nejnovější výsledky a pak web nasadí.

GitHub Pages posílá soubory s desetiminutovou cache. Aby prohlížeč nespojil nové HTML se
starým stylem, nasazení přidá k odkazu na `styles.css` verzi podle commitu
(`styles.css?v=1a2b3c4d`). V repu odkaz zůstává obyčejný `styles.css`.

### Časté úpravy

- **Hráčky a realizační tým**: sekce `id="tym"`. Každá hráčka je jedna `<li class="player">`
  v `<ul class="squad">`: jméno a případně odznaky (`badge--rep` R = reprezentantka,
  `badge--role` B = brankářka, T = hrající trenérka). Hráčky drž abecedně, na webu se řadí
  do dvou sloupců shora dolů. Při přidání nebo odebrání hráčky oprav i počet v nadpisu
  (`subhead__count`). Člen realizačního týmu je `<li class="staff__person">` se jménem a rolí.
- **Fotky do galerie**: velká verze do `img/galerie/NN.jpg` (delší strana max. 1600 px),
  náhled do `img/galerie/NN-n.jpg` (šířka 720 px). Na Macu:

  ```bash
  sips -Z 1600 fotka.jpg --out img/galerie/29.jpg
  ```

  ```bash
  sips --resampleWidth 720 img/galerie/29.jpg --out img/galerie/29-n.jpg
  ```

  Pak přidej `<li>` do `<ul class="gallery">` podle ostatních (i s `width`/`height`
  náhledu a popisem v `alt`). Prvních 13 fotek je vidět hned, zbytek pod tlačítkem.
- **Rozpis zápasů**: na webu je vidět 4 zápasy kolem dneška (poslední odehraný a další),
  zbytek je pod tlačítkem. Počet je `SHOW` ve skriptu na konci `index.html`.
  Zápasy samotné se neupravují v `index.html`, ale v `data/season.json` (viz níže).
- **Příští zápas**: červená lišta pod menu a červený pás s odpočtem nad rozpisem se plní
  samy z rozpisu. Berou první zápas, od jehož výkopu ještě neuběhly 2 hodiny, takže se
  po zápase samy přepnou na další; během zápasu ukazují „Právě hrajeme“ a po posledním
  zápase sezony zmizí. Když se ten den na stejné hale hraje víc zápasů (turnajové dny),
  ukážou všechny i s časy. Tlačítko „Přidat do kalendáře“ v pásu stáhne zápasy toho dne
  (.ics), „Jak se dostat do haly“ otevře halu v Google Mapách. Stejné tlačítko pod
  rozpisem stáhne všechny zápasy Tequilek; oba kalendáře si stránka skládá z rozpisu,
  takže nic dalšího se neudržuje.

## Výsledky a tabulka (automaticky)

Během sezony se skóre zápasů a ligová tabulka doplňují samy, nikdo nemusí nic přepisovat.

**Odkud.** Tequilky hrají v sezoně 2026/27 2. futsalovou ligu žen, skupinu východ.
Výsledky bere skript z webu ligy <https://2lz.futsalliga.cz>: rozpis a výsledky z
[`/matches/2027/11`](https://2lz.futsalliga.cz/matches/2027/11), tabulka ze
[`/standings/2027/11`](https://2lz.futsalliga.cz/standings/2027/11)
(2027 = sezona 2026/27, 11 = skupina Východ, 8 = Západ; 1. liga žen je na
lz.futsalliga.cz bez čísla skupiny). Je to veřejná stránka bez ochrany proti robotům.
Liga tam rozpis doplňuje sama a někdy až po začátku sezony: dokud je stránka prázdná,
skript nic nemění a nehlásí chybu (nejdéle 14 dní po našem prvním zápase). fotbal.cz se automaticky nečte: je za
ochranou Cloudflare a jeho podmínky převzetí obsahu bez souhlasu FAČR zakazují. Odkazy
„Detail“ u zápasů na fotbal.cz ale vedou dál.

**Kdy.** Jen v hrací dny. U každého našeho zápasu, který ještě nemá skóre, se workflow
spustí 75 minut po výkopu (liga zveřejňuje výsledky hned po zápase) a navíc každý hrací den
večer ve 20:17 jako záloha. Mimo hrací dny neběží vůbec. Časy jsou napevno v `deploy.yml`
mezi řádky `BEGIN`/`END`, generuje je `python3 scripts/make_schedule.py` z `data/season.json`.
**Když se přidá nebo přesune zápas, skript pusť znovu a výsledek commitni**, jinak běh
proběhne v původní čas. GitHub občas spustí plánovaný běh se zpožděním (i o hodiny); výsledek
pak naběhne později, ale naběhne. Po sezoně nebo v létě bez commitů GitHub plánované běhy
po 60 dnech vypne, před novou sezonou je stačí zapnout v záložce Actions.

**Co se stane při běhu.**

1. Job `results` spustí `python3 scripts/update_results.py`. Skript:
   - stáhne rozpis a najde zápasy Tequilek; ke každému zápasu v
     `data/season.json` (páruje se podle dvojice domácí–hosté) doplní skóre, halu a
     případně nový termín, pokud liga zápas přesunula;
   - stáhne tabulku; dokud liga žádnou nezveřejní, zůstává na webu abecední nulová tabulka.
     Liga v tabulce ukazuje jen týmy, které už hrály; ostatní skript doplní dolů s nulami;
   - z `data/season.json` znovu vygeneruje rozpis v `index.html` (mezi
     `<ol class="fixtures" id="fixtures">` a `</ol>`) a tělo tabulky (`<tbody>` v
     `<table class="standings">`), k tabulce napíše „Aktualizováno <datum> podle
     futsalliga.cz“ a po prvním výsledku změní v úvodu „Sezona začíná“ na „Sezona začala“.
2. Když se něco změnilo, bot `github-actions[bot]` to commitne
   („results: update from futsalliga.cz“) a job `deploy` web hned nasadí.
   Když se nic nezměnilo, plánovaný běh skončí bez nasazení.

Na webu pak u odehraného zápasu svítí skóre (výhra červeně, prohra černě, remíza šedě)
a v popisku „výhra“ / „prohra“ / „remíza“.

**Když se něco pokazí.** Pokud 2lz.futsalliga.cz nejde, změní vzhled stránky nebo vrátí
nesmyslná data (neznámý nebo zdvojený tým v tabulce, zápas, který v našem rozpisu není), skript
nic nepřepíše, skončí chybou a GitHub pošle majiteli repa e-mail o neúspěšném běhu.
Web zůstane v posledním dobrém stavu.

Lokálně se dá skript pustit kdykoli (jen standardní Python 3.9+, nic se neinstaluje):

```bash
python3 scripts/update_results.py
```

Napíše buď `updated: …`, nebo `nothing new: …`. Druhé spuštění po sobě nikdy nic nezmění.

### Ruční zásahy

- **Neupravuj rozpis přímo v `index.html`.** Příští běh ho přegeneruje ze
  `data/season.json` a ruční úprava zmizí. Úpravy dělej v `data/season.json` a pak
  spusť skript (nebo ruční workflow), který je propíše do stránky.
- **Liga má špatnou halu**: v `data/season.json` oprav `venue` a přidej
  `"keep_venue": true`, skript ji pak nepřepíše (tak je to u 13. 12., hraje se v
  Malých Hošticích, liga uvádí Senice n/H.).
- **Výsledek dřív, než ho má liga**: zapiš ho do `data/season.json` jako
  `"score": [domácí, hosté]`, např. `[3, 1]`. Skript ho nechá, dokud liga nezveřejní svůj,
  pak použije ten ligový.
- **Odložený zápas**: `"postponed": true` přidá k zápasu „odloženo“. Nový termín doplní
  skript sám, jakmile ho liga zveřejní.
- **Jiné jméno týmu**: liga občas píše názvy jinak (např. „Rakovec Kotvrdovice“ místo
  „TJ Rakovec Kotvrdovice“). Převod na názvy z našeho rozpisu je ve slovníku `NAMES` na
  začátku skriptu; neznámý zápas skript zastaví chybou, takže se to nepřehlédne.

### Nová sezona

Jednou ročně, po vylosování nové sezony:

1. Nový `data/season.json`: zápasy Tequilek s `round`, `kickoff`, `home`, `away`,
   `fotbal` (odkaz na detail zápasu), `venue`, `score: null`, `postponed: false`.
   Nejrychleji z kalendáře soutěže na fotbal.cz („Export do kalendáře“, .ics): každá
   událost má odkaz na zápas v `UID`, čas, halu a číslo kola na konci čísla utkání.
2. Ve skriptu `BASE`, `SEASON = "2028"` (rok, kdy sezona končí) a `GROUP` podle ligy
   a skupiny, a `NAMES`, pokud liga píše některý tým jinak.
3. V `index.html` nadpis „Sezona 2026/27“, text v úvodu a „Sezona začíná …“, štítek
   ligy nad nadpisem v úvodu stránky, počet zápasů u rozpisu, abecední nulová tabulka
   nových týmů a odkazy na fotbal.cz (kalendář soutěže, celý rozpis, tabulka).
4. Pustit skript lokálně, zkontrolovat výsledek v prohlížeči, pushnout.

## Hosting a doména

- **Web**: GitHub Pages z tohoto repa (`rstix/tequilky-landing`), nasazuje GitHub Actions.
  HTTPS certifikát vydává GitHub sám.
- **Doména a DNS**: Forpsi (admin.forpsi.com). Čtyři A záznamy na GitHub Pages
  (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) a `www` jako CNAME na
  `rstix.github.io`. Ostatní záznamy (MX, SPF, DKIM, DMARC, SRV, autoconfig) patří
  týmovému e-mailu, nemazat. DNSSEC je zapnutý: měnit záznamy, ne nameservery.
- **E-mail** `info@futsal-tequilky.cz` běží u Forpsi.
- „Hosting“ SuperSite Easy u Forpsi je jen stavebnice webu bez FTP; tenhle web na něm neběží.

## Kontaktní formulář

Formulář v sekci Kontakt posílá zprávy přes službu [FormSubmit](https://formsubmit.co)
na `info@futsal-tequilky.cz`. Je aktivovaný (aktivace proběhla potvrzovacím e-mailem na
tu adresu). Při změně adresy se musí nová adresa znovu aktivovat: první zpráva na ni
přijde jako žádost o potvrzení.

Ochrana proti spamu je neviditelná, návštěvník nic neodklikává:

- adresa endpointu se skládá až v JavaScriptu, takže ji roboti v HTML nenajdou;
- formulář odeslaný dřív než 3 s po načtení stránky se zahodí;
- skryté pole `_honey`, které vyplní jen robot;
- `_blacklist` s typickými spamovými slovy.

Robot dostane stejné „Děkujeme, zpráva byla odeslána.“ jako člověk, jen se nic neodešle.
Bez JavaScriptu formulář nahradí odkaz na e-mail.
