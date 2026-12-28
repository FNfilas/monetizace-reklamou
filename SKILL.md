---
name: "monetizace-reklamou"
description: "Použij vždy, když se navrhuje, programuje nebo vylepšuje hra, chat agent, seznamka, streaming či jiná aplikace, která má vydělávat na reklamách nebo má lidi víc bavit a vracet (ads, rewarded, retence)."
---

# Monetizace reklamou

Cíl: aplikace, ke které se lidé rádi vracejí a ve které reklama sedí tak přirozeně, že ji uživatel často spustí sám. Reklama se navrhuje zároveň s hlavní smyčkou aplikace, ne až nakonec.

Výchozí inspirace je rozbor hry Block Blast (reel od ayoships, 13. 10. 2026). Skill z něj bere to, co vydělává, a převádí to do podoby, která projde obchody s aplikacemi, reklamní sítí a právem EU.

## Jak postupovat

1. **Zjisti základ.** Z kódu a zadání vyčti typ aplikace, platformu, cílový věk, země a stav (nápad, prototyp, vydáno). Ptej se jen na to, co z toho nejde poznat a co mění návrh, hlavně zda aplikaci používají děti.
2. **Popiš hlavní smyčku** jednou větou: co uživatel dělá, co za to dostane, proč to udělá znovu. Když je smyčka slabá, oprav nejdřív ji. Reklama ve špatné aplikaci jen zrychlí odchod.
3. **Najdi dvě mapy míst:**
   - *přirozené pauzy*: konec kola, uložený výsledek, dokončený úkol, konec dílu
   - *chvíle, kdy uživatel něco chce*: pokračovat, další pokus, víc limitu, zdvojnásobit odměnu
4. **Přiřaď formáty.** Ke chvílím, kdy něco chce, patří dobrovolná reklama s odměnou (rewarded). K pauzám patří celoobrazovková reklama (interstitial), a to s limity.
5. **Nastav limity ve vzdálené konfiguraci**, aby šly měnit bez nové verze.
6. **Naprogramuj** podle části Architektura.
7. **Měř a testuj** podle části Měření.
8. **Projdi kontrolní seznam** a odevzdej výstup podle šablony na konci.

## Co říká video a jak to stavět

Tvrzení pocházejí od jednoho vývojáře, který hru dekompiloval. Studio Hungry Studio se k nim podle médií nevyjádřilo. Nezávislý rozbor snímků považuje sběr dat, model v telefonu a logiku oživení za doložené. Zmanipulovaný další tah a tajný přídavek ke skóre za doložené nepovažuje.

| Mechanismus z videa | Proč to funguje | Jak to postavit |
|---|---|---|
| Model odhadne hodnotu hráče z telefonu, země a dřívějších reklam | Různí lidé mají pro inzerenty různou cenu | Odhad použij jen na reklamní stranu: cenová minima, výběr sítě, počet nabídek, kdy nabídnout verzi bez reklam. Se souhlasem uživatele. Do obtížnosti nevstupuje. |
| Hra nejdřív pomáhá, pak přitvrdí | Střídání úspěchu a výzvy drží pozornost | Obtížnost podle dovednosti a délky kola, stejná pravidla pro všechny. Napiš do nápovědy, že se hra přizpůsobuje. |
| Prohra přijde, když je nachystaná drahá reklama | Po těsné prohře chce člověk pokračovat nejvíc | Reklamu načti předem a nabídku ukaž po skutečné prohře. Chvíle s nejvyšší motivací vzniknou samy, když je hra dobře vyladěná. |
| Oživení za reklamu | Nejsilnější místo pro rewarded | Jednou za kolo, jasně napsaná odměna, stejně viditelné tlačítko Ne. Po oživení dej hráči reálnou šanci, jinak příště neklikne. |
| Tajných až 10 % ke skóre po oživení | Radost z rekordu vrací lidi zpět | Totéž viditelně: „Bonus za pokračování +10 %“. V žebříčku veď skóre bez bonusu. |
| Testy, v které minutě má hráč prohrát | Načasování mění výdělek | Testuj načasování a podobu *nabídky*, ne okamžik prohry. |

### Hranice, kterou agent drží

**Stav reklamy nikdy není vstupem do logiky aplikace.** Hra, odpověď chatbota, pořadí profilů ani dostupnost funkce nesmí záviset na tom, jestli je načtená reklama a kolik nese.

Agent proto nestaví: schválně neřešitelné tahy kvůli reklamě, tajně upravené skóre, vymyšlené lajky, zprávy nebo profily, falešné odpočty, skrytý nebo miniaturní křížek a reklamu vydávanou za obsah.

Důvod je praktický. Klamání spotřebitele je v EU zakázané už dnes, reklamní síť může vypnout účet, obchod aplikaci stáhnout a kód jde dekompilovat. U hry Block Blast stačilo k virálnímu videu a kritickým článkům samotné obvinění, i když část tvrzení doložená není. Když si o takovou věc uživatel řekne, řekni to jednou větou a rovnou postav poctivou variantu z tabulky.

## Co lidi drží v aplikaci

- **Start do pár vteřin.** První radost dřív než registrace, souhlasy navíc a obchod.
- **Jasný malý cíl** a hned vedle něj další větší.
- **Okamžitá odezva**: pohyb, zvuk, vibrace. Každou jde vypnout.
- **Viditelný pokrok**: osobní rekord, úrovně, sbírka, historie.
- **Obtížnost mírně nad schopnostmi.** Terénní experiment ve freemium hře (Ascarza, Netzer, Runge) zjistil, že lehčí obtížnost zvedla zapojení i dlouhodobé udržení. Snadnější hra tedy může vydělat víc, protože hráč uvidí reklamy i příští měsíc.
- **Důvod přijít zítra**: denní výzva, nový obsah, série dnů s možností den vynechat.
- **Sdílení výsledku** jedním klepnutím.

Série, upozornění a automatické přehrávání dej do nastavení s vypínačem. Návrh EU nařízení o digitální spravedlnosti takové vypínače předpokládá a dodělávat je zpětně je dražší.

## Formáty

| Formát | Kde | Zásada |
|---|---|---|
| Rewarded | Chvíle, kdy uživatel něco chce | Souhlas před každou reklamou, předem jasná odměna, odměna vždy dorazí |
| Interstitial | Skutečná pauza | Nikdy při startu, odchodu, uprostřed činnosti ani hned po jiné reklamě |
| Native | Seznam, feed, balíček karet | Zřetelný štítek Reklama a odlišný vzhled |
| Banner | Klidné obrazovky | Mimo dosah tlačítek kvůli nechtěným klikům |
| Bez reklam | Nastavení a po několikáté reklamě | Jednorázový nákup nebo předplatné |

Veřejné ceny za tisíc zobrazení (eCPM) dávají pořadí rewarded, interstitial, native, banner. Stejné místo se ale mezi zdroji liší i víc než dvakrát. Americká čísla nikdy nedávej do odhadu pro Česko, vezmi aktuální data pro danou zemi nebo rozsah označ jako odhad.

Po prohře vždy nejdřív dokonči nabídku oživení. Interstitial před ní zablokuje cennější reklamu a naštve člověka ve špatnou chvíli.

## Podle typu aplikace

Limity jsou výchozí body k testování, ne ověřené normy.

### Hry
- Rewarded: oživení 1× za kolo, dvojnásobná odměna, nápověda, denní truhla.
- Interstitial: po obrazovce s výsledkem, první nejdřív ve druhém sezení, mezera aspoň 2 minuty.
- U skládaček garantuj, že z nabídnutých dílků jde aspoň jedna kombinace položit, dokud to deska dovolí.

### Chat agent a AI asistent
- Reklama stojí **pod hotovou odpovědí** v označeném rámečku. Model o ní neví a inzerent odpověď neovlivní. Podobně to popisuje OpenAI u ChatGPT.
- Rewarded: víc zpráv, silnější model na pár dotazů, delší soubor, export.
- Bez reklam u zdraví, financí v tísni, krizových a intimních témat a u nezletilých.
- Obsah konverzace neposílej inzerentům. Cílit jde podle hrubého tématu a se souhlasem.
- Technicky odděl: 1. vygeneruj odpověď, 2. samostatná služba vybere reklamu podle tématu, 3. klient ji vykreslí zvlášť.

### Seznamka a aplikace s přejížděním karet
- Hlavní příjem bývá předplatné, reklama vydělává na neplatících.
- Native karta mezi profily, na začátek zhruba 1 na 12 až 15 karet, nikdy první. Na první pohled nesmí vypadat jako skutečný člověk.
- Rewarded: vrácení přejetí, pár lajků navíc, krátké zviditelnění.
- Do soukromých zpráv reklamu nedávej. AdMob má pro soukromou komunikaci zvláštní pravidla.
- Orientace, poloha ani zprávy neslouží k cílení.

### Streaming a video
- Počítej v minutách reklam na hodinu. Placené služby s reklamou mívají zhruba 4 až 6. Jeden výzkum z roku 2026 našel toleranci kolem 4 minut, jiný u živých přenosů 8,7.
- Bloky dávej do střihů a konců scén, ne doprostřed věty. Stejný inzerent nejvýš jednou za blok.
- Reklama při pauze je místo navíc, které neprodlužuje bloky. Začni jednou za sezení.
- Rewarded: jedna delší reklama za díl bez přerušení.
- Nech pokračovat ve sledování přesně tam, kde divák skončil.

### Nástroje (skener, čistič, převodník, editor)
- Interstitial až po dokončeném výsledku, nikdy mezi klepnutím a akcí.
- Rewarded: dávkové zpracování, export ve vyšší kvalitě, denní limit navíc.
- Kdo otevře aplikaci jednou za měsíc, na reklamě vydělá málo. Zvaž jednorázový nákup.

### Když aplikaci používají děti
- Jen kontextová reklama od sítě s pravidly pro děti, žádné profilování, rodičovská brána u nákupů a odkazů ven.
- Žádný nátlak přes série, odpočty nebo smutné postavičky.
- Kategorie Kids na App Store reklamu třetích stran povoluje jen výjimečně. Často je lepší placená aplikace.

## Architektura

```
app/
  core/      logika hry nebo služby, neimportuje nic z ads/
  ads/
    policy   čistá funkce: smím teď ukázat reklamu?
    service  SDK, mediace, předběžné načítání, odměny
    consent  souhlas a věk, běží před inicializací SDK
  config/    vzdálená konfigurace a testy
  analytics/ události
```

Nabídku rewarded zobraz, jen když je reklama opravdu načtená. Když není, tlačítko skryj a hru nech běžet dál beze změny.

### Výchozí konfigurace

```json
{
  "interstitial": {
    "graceSessions": 1,
    "minPlaytimeS": 180,
    "cooldownS": 120,
    "quietAfterRewardedS": 120,
    "maxPerSession": 4,
    "maxPerDay": 12
  },
  "rewarded": { "revivePerRound": 1, "maxPerDay": 15 },
  "offerAdFreeAfterInterstitials": 6
}
```

### Rozhodovací funkce (JavaScript, otestováno)

```js
function canShowInterstitial(s, c, now) {
  const since = (t) => (t ? (now - t) / 1000 : Infinity);
  return !s.adFree
    && s.atNaturalBreak
    && s.sessionIndex > c.graceSessions
    && s.playtimeS >= c.minPlaytimeS
    && since(s.lastInterstitialAt) >= c.cooldownS
    && since(s.lastRewardedAt) >= c.quietAfterRewardedS
    && s.shownThisSession < c.maxPerSession
    && s.shownToday < c.maxPerDay;
}
```

`sessionIndex` začíná od 1 a časy jsou v milisekundách.

### Test férovosti

Přidej ho do každého projektu. Se stejným semínkem náhody a stejnými tahy musí hra dopadnout stejně bez ohledu na reklamu:

```js
assert.deepEqual(
  play({ seed: 42, ads: { ready: false, ecpm: 0 } }),
  play({ seed: 42, ads: { ready: true, ecpm: 99 } })
);
```

## Měření

Události: `ad_offer_shown`, `ad_offer_accepted`, `ad_offer_declined`, `ad_started`, `ad_completed`, `ad_reward_granted`, `ad_failed`, `session_end`. U každé ukládej místo, formát, síť, variantu testu a skutečný výnos.

- **Příjem na aktivního uživatele za den (ARPDAU)** = součet přes formáty (zobrazení na uživatele × eCPM ÷ 1000)
- **Příklad s vymyšlenými čísly:** 2 rewarded × 10 $ + 4 interstitial × 4 $ dá 0,036 $ na uživatele, tedy 360 $ denně při 10 000 uživatelích.
- **Celková hodnota uživatele** = ARPDAU × průměrný počet aktivních dnů. Proto se nikdy nerozhoduj jen podle ARPDAU.

Pravidla testů:
1. Měň jednu věc naráz a předem napiš, co má vzrůst a co nesmí klesnout.
2. Hlídej návrat 1., 7. a 30. den, délku sezení, hodnocení a odchod hned po reklamě.
3. Variantu nasaď, jen když roste celková hodnota uživatele. Vyšší denní příjem s horším sedmým dnem je obvykle ztráta.
4. Když nabídku přijímá málo lidí, zlepši odměnu nebo místo, nepřidávej počet.

## Pravidla platforem a právo

Stav k 28. 12. 2026. Před vydáním ověř aktuální znění, pravidla se mění. Nejde o právní radu.

- **Google Play:** celoobrazovková reklama nesmí překvapit na začátku úrovně nebo obsahu a musí jít zavřít do 15 sekund. Dobrovolná rewarded má výjimku. https://support.google.com/googleplay/android-developer/answer/9857753
- **AdMob interstitial:** ne při spuštění a odchodu, nejvýš jedna na dvě akce uživatele, ne dvě za sebou. https://support.google.com/admob/answer/6201362
- **AdMob rewarded:** souhlas před každou, předem uvedená odměna, žádné peníze ani dárkové karty, odmítnutí nesmí omezit běžné používání. https://support.google.com/admob/answer/7313578
- **App Store:** reklama jen v hlavní aplikaci (ne ve widgetech a upozorněních), viditelné zavření, možnost nahlásit nevhodnou reklamu, zákaz umělého zvyšování zobrazení, sledování jen po povolení. Odměnit zhlédnutí reklamy se smí. https://developer.apple.com/app-store/review/guidelines/
- **Souhlas v EU:** pro personalizované reklamy Google je potřeba certifikovaná souhlasová platforma s TCF, jinak běží jen omezené reklamy. https://support.google.com/admob/answer/13554116
- **Právo EU dnes:** zákaz nekalých a klamavých praktik (směrnice 2005/29/ES), GDPR u profilování a souhlasu, u online platforem i nařízení DSA.
- **Právo EU v přípravě:** Digital Fairness Act, návrh z 11. 11. 2026, zatím neplatí. Míří na manipulativní rozhraní a návykové prvky a počítá s možností je vypnout. Související návrh mluví o pokutách až 6 % celosvětového obratu. https://en.wikipedia.org/wiki/Digital_Fairness_Act

## Kontrolní seznam před vydáním

- [ ] `core/` neimportuje nic z `ads/` a test férovosti prochází
- [ ] Souhlas a věk se řeší před spuštěním reklamního SDK
- [ ] První sezení je bez interstitialu
- [ ] Každá rewarded má jasnou odměnu a stejně viditelné Ne
- [ ] Odměna dorazí i po pádu aplikace nebo výpadku sítě
- [ ] Bez internetu a bez načtené reklamy aplikace funguje normálně
- [ ] Reklamy jsou označené a nejdou splést s obsahem
- [ ] Ve vývoji běží jen testovací reklamy, na vlastní ostré se nekliká
- [ ] Limity jdou změnit na dálku a existuje vypínač všech reklam
- [ ] Série a upozornění jdou vypnout

## Co odevzdat

U návrhu dodej tyto části, u programování rovnou kód a krátké shrnutí:

1. **Hlavní smyčka** jednou větou a co na ní zlepšit
2. **Mapa reklam:** tabulka místo, formát, co uživatel získá, limit
3. **Konfigurace** upravená pro tuto aplikaci
4. **Odhad příjmu** ve třech variantách s uvedenými předpoklady
5. **První tři testy** a co u nich nesmí klesnout
6. **Rizika** podle cílové země a věku

## Zdroje k případu

- Video: https://www.instagram.com/reel/DecfvksvHiW/
- Rozbor tvrzení po snímcích: https://acidalchamy.com/blog/block-blast-ad-harvest-fact-check
- Článek o kauze: https://www.thestar.com.my/tech/tech-news/2026/10/28/is-block-blast-rigged-a-developer-decompiled-the-viral-game-to-find-out
- Obtížnost a udržení hráčů: https://business.columbia.edu/sites/default/files-efs/citation_file_upload/Personalized_games.pdf
- Reklama bez ztráty hráčů (Sensor Tower): https://investgame.net/wp-content/uploads/2026/03/2026-03-26-st-adhybrid-monetization_wp.pdf
