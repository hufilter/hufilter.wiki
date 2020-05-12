# Üdv a hufilter honlapján!

## For non-hungarian speakers
This is a filter list for Adblock Plus for mostly hungarian sites. Probably not useful for you :) However you can try to reach the team in english, too.

## Mi a "hufilter" ?
A hufilter egy közösségi projekt egy magyar szűrőlista létrehozására és karbantartására. A Github commit history-n kívül az alábbi személyek járultak hozzá (a Github előtt a szűrőben voltak közvetlenül listázva):

* Erdős Árpád.
* hdc
* Keresztfalvi Béla
* S.L.
* Kovi
* Bortnyák Roland
* zamiere
* Famlam
* Ares2
* Kovacs Attila

Köszönet nekik érte! 

A hufilter technikailag egy szöveges szűrőszabály lista, amit egy reklámblokkoló tud felhasználni arra, hogy bizonyos elemek (reklámokat, trackereket, stb) megjelenését vagy funkcionalitását letiltsa a megtekintett oldalakon.

### Milyen hufilter változatok vannak?
- [hufilter.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter.txt)
  - Ez az alap szűrő, minden szabállyal.
- [hufilter-dns.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-dns.txt)
  - Domain alapú szűrő, kevesebb szabállyal. Tipikusan hálózati szintű blokkoláshoz ajánlott, pl. Pi-hole mellé.

## Ajánlott reklámblokkolók

Íme egy összegzés az ajánlott reklámblokkolókról. A legtöbb elérhető magyar nyelven is.

- Rendszerszintű blokkoláshoz:
  - Ezek a programok az operációs rendszer szintjén blokkolják a reklámokat. Az a nagy előnyük, hogy nincsenek kiszolgáltatva a böngésző API-jának és több programot is meg tudnak szűrni.
  - Windows
    - [AdGuard for Windows](https://adguard.com/en/adguard-windows/overview.html) (fizetős)
  - Mac
    - [AdGuard for Mac](https://adguard.com/en/adguard-mac/overview.html) (fizetős)
  - Mobiltelefon
    - [AdGuard for Android](https://adguard.com/en/adguard-android/overview.html) (fizetős)
    - [Blokada](https://blokada.org/)
    - Ezeket külön APK-val kell telepíteni, mivel a Google kitiltotta őket a Play Áruházból (tippelj, miért).

- Chrome alapú böngészőkhöz:
  - [uBlock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm?hl=hu)
  - [AdGuard](https://chrome.google.com/webstore/detail/adguard-adblocker/bgnkhhnnamicmpeenaelnjfhikgbkllg?hl=hu)
  - [Adblock Plus](https://chrome.google.com/webstore/detail/adblock-plus-free-ad-bloc/cfhdojbkjhnklbpkdaibdccddilifddb?hl=hu)

- Firefoxhoz:
  - [uBlock Origin](https://addons.mozilla.org/hu/firefox/addon/ublock-origin/)
  - [AdGuard](https://addons.mozilla.org/hu/firefox/addon/adguard-adblocker/)
  - [Adblock Plus](https://addons.mozilla.org/hu/firefox/addon/adblock-plus/)
  - [Facebook Container](https://addons.mozilla.org/hu/firefox/addon/facebook-container/)  (ezt ajánlott telepíteni a reklámblokkoló mellé)

- Hálózati szintű blokkoláshoz:
  - Ezeket érdemes úgy beállítani, hogy a routered szintjén blokkoljanak, és akkor az összes csatlakozott eszközre kihatással lesznek.
  - [AdGuard DNS](https://adguard.com/en/adguard-dns/overview.html)
  - [Pi-hole](https://pi-hole.net/)
  - [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)

- Mobiltelefonhoz
  - Lehetőség szerint rendszerszintű/hálózatszintű blokkolást is használj mobilhoz.
  - A mobilos Firefox támogatja a kiegészítőket, így az előbb felsorolt kiegészítők telepíthetők hozzá.
  - Használj olyan böngészőt, ami blokkolja a reklámokat, pl. Opera, Brave.

### Megjegyzések
- A fizetős programok meg vannak jelölve fizetősként a listában, próbaidő alatt kipróbálhatók. Döntsd el, neked megérik-e.
- Az AdBlock Plus bővítmény az uBlockkal és az AdGuarddal szemben kevesebb szűrést tud (pl. nem tud inline scripteket szűrni, amiket arra is használnak, hogy "kapcsold ki a reklámblokkolót" üzeneteket jelenítsenek meg, és meggátolhatják, hogy hozzáférj az oldalhoz).
- Bizonyos reklámblokkolókhoz elképzelhető, hogy hozzá kell adnod külön a hufiltert, mivel nincs a telepített szűrők között.
- A hálózati szintű blokkoláshoz a hufilter-dns.txt szűrőt használd (lásd az előző fejezetben).

## Szűrési irányelvek

A szűrés nem korlátozódik kizárólag csak reklámokra, más tartalmi elemeket is módosíthat.

A hufilter szabályai alapvetően szubjektíven, saját megérzés alapján vannak összeállítva. A hufilter karbantartói csapat fenntartja hogy bármely beküldést vagy kérést elfogadjon vagy elutasíton, akár indoklás nélkül is. A szűrési irányelvek nem kőbe vésett szabályok, hanem inkább egy általános tájékoztató a főbb mögöttes elvekről - szélsőséges esetben akár olyan szűrőszabály is bekerülhet, ami nem indokolható az irányelvekkel vagy ellenkezik velük.  Ez egy kicsit nyersen hangozhat, de fontos hogy ebben a kérdésben mindenki tisztán lássa a hufilter karbantartói csapat álláspontját és megelőzzük az esetleges későbbi félreértéseket.

A szűrőszabályokat beküldők az itt leírtakat elfogadják és egyetértenek vele. 

A hufilternek nem célja semelyik oldal működésének tönkretétele vagy ellehetetlenítése, bár néha megeshet hogy egy-egy nem kívánatos tartalmat szűrő szabály sajnos olyan bonyolult, hogy összeakad a reklámtól független funkciókkal.

A hufilter nem foglalkozik meghívásos oldalak szűrésével. Az indok egyszerű: nincs gyors és egyszerű mód a beküldött szabályok ellenőrzésére. És kérlek ne küldj meghívót sem.

A hufilter nem foglalkozik a nemzetközi social media oldalak pl. Youtube, Twitter, Facebook szűrésével (beleértve ezek gombjait és widgetjeit más külső oldalakon). Ha ezeket szeretnéd szűrni, akkor több listára is fel lehet iratkozni, ezek hatása ilyenkor összeadódik, a hufiltert javasolt nemzetközi listákkal kiegészíteni (pl Easylist / EasyPrivacy: https://easylist.to ). Azonban hiba bejelentése előtt kérlek kapcsolj ki minden más listát legalább egy próba erejéig, hogy biztosan meg tudj győződni arról hogy a hufilter okozza a bajt.

A hufilter nem foglalkozik "ingyenfilmes" oldalak szűrésével sem. Ha küldesz be ilyen szabályt, akkor ha ránézésre nem problémás, bekerülhet, de igazából senkinek se ajánlott hogy ilyen oldalakat nézegessen. A folyamat szerzői jogi oldalról nézve minimum szürke, és az oldalak tele vannak mindenféle kétes dologgal (ad / adware / coin bányászó kód / stb), a tartalom minősége is igen változó... Amióta van Magyarországon Spotify, Netflix és HBO GO, van legális alternatívája a közmédián kívüli tartalomfogyasztásnak. 

## Szűrőszabályok szerkesztése, beküldése, módosítása

A szabályok szintaxisa jelenleg az Adblock Plus pluginét követi, a leírást [ITT](https://adblockplus.org/en/filters) találod. 

Ha van időd, [ezzel](https://arestwo.org/famlam/redundantRuleChecker.html) a segédprogrammal ellenőrizni lehet a szűrőt. Az ellenőrzőért köszi "Famlam"! Az ellenőrzés eredményét alaposan meg kell vizsgálni, mielőtt arra alapozva a hufiltert módosítod, mert a program tévedhet is, illetve bizonyos funkciói csak tippeket adnak hogy mit érdemes jobban megvizsgálni az ezernyi kódsor közül.

1. A beküldésért felelősséget vállalsz, elérhetőséggel (Github account elég) arra az esetre ha probléma vagy megkeresés lenne a munkáddal kapcsolatban. Anonim beküldések válasz nélkül el lesznek utasítva.  
1. Elfogadod hogy a közreműködésed, ha bekerül, a hufilter mindenkori licenszelésével megegyező licensz alatt kerül publikálásra.
1. Elfogadod a fenti szűrési irányelveket, és azt is, hogy munkád hogy attól függetlenül is kerülhet elfogadásra vagy elutasításra
1. Teszteled a beküldést hogy legjobb tudásod szerint ne okozzon működésbeli problémát az érintett oldalakon
1. Ne küldj whitelist-et. A hufilter már így is bonyolult, de whitelistekkel egyenesen átláthatatlan lenne. Szűrj specifikusabban, még akkor is ha így több szabály keletkezik. 
1. Ne küldj nyomós ok nélkül teljes domaint tiltó szabályt
1. A beküldés formája Github PR-ben (Pull Request), mindenképpen megjegyzéssel ellátva (pontosan mit és miért módosít).  



## Hibabejelentés

Ha nem az Adblock Plus bővítményt használod, előfordulhat hogy a szabályok nem, vagy nem úgy működnek ahogy ABP alatt. Ez nem hiba. Ha esetlek Ublock-kal tapasztalsz nem várt működést, a "Értelmezze és alkalmazza a kozmetikai szűrőket" opció megváltoztatása lehet hogy segít a problémán.

1. Ha valami nincs kiszűrve egy oldalon az nem hiba. Új reklám kiszűrésére a legjobb mód, ha írsz egy szűrőszabályt rá és beküldöd. Ha küldesz be szűrőszabályt, amit kipróbáltál és nem teszi tönkre az oldal funkcióit, működését, akkor bekerülhet a hufilterbe.
1. Ha bekapcsolt Adblock mellett is rengeteg reklámot látsz, először is győződj meg hogy nincs vírusod, nem támadta-e meg a géped trójai program, vagy spyware. Ha egyedül nem boldogulsz akkor fordulj szakemberhez, egy korrekt számtech boltban tudnak árajánlatot adni a géped átnézésére. Igen, árajánlatot - bár hufilter, az Adblock és a Firefox ingyen van, de ez sok-sok ember áldozatos szabadidőben végzett önzetlen társadalmi munkájának az eredménye, amiből nem szabad általánosítani.
1. Ellenőrizd hogy a böngésződ és a pluginok naprakészek-e, azaz mindenből az utolsó kiadott stabil verzió van-e feltelepítve.
1. Kapcsold ki az Adblock Plus-t a Firefoxban. Ha így is rosszul jelenik meg az oldal, nem a hufilter miatt van. Nem is az Adblock+ miatt van.
1. Nézd át az Adblock Plus konfigodat. Kapcsolj ki egy próba erejéig mindent a hufilteren kívül (saját szabályaid, más listák). Ha így megjavul, a hiba nem a hufilterben van.
1. Ha a fentiekkel nem sikerült megoldani, akkor sajnos a hiba nagy valószínűséggel a hufilterben van. Használd a Github Issue Tracker-ét (https://github.com/hufilter/hufilter/issues/new), screenshotot mindenképp küldj és hasznos ha leirod pár szóban hogy mit kellene látni rajta. A "hiábás a szűrő", "nem működik", "javítsák meg" stílusú, unkonstruktív / követelőző bejelentések válasz nélkül a kukában végzik.

## A reklámszűrés hatásai
Ha egy jól működő szűrőt használsz, ami nem tölti le a reklámokat egy weboldalról, akkor azt az oldal tulajdonosának bevétel kiesést okoz. A reklámozók az elért közönség alapján fizetnek a felület tulajdonosának, és ha ez a szám drasztikusan lecsökken akkor az oldal bevétel nélkül marad, és akár tönkre is mehet. Ha értékesnek tartod a tartalmat, esetleg érdemes kikapcsolni a reklámblokkolót az adott oldalon vagy akár előfizetni / támogatni az oldalt valami módon.

Természetesen ez nem kötelező, abszolút a Te döntésed, a hufilter és a pluginok működését nem befolyásolja.

## A kötelező jogi szöveg

_A szűrőre mindenki a saját felelősségére iratkozik fel, a feliratkozás terheit viseli, hasznát húzza. A szűrőre való feliratkozás a jelen oldalon közölt felhasználási feltételek automatikus elfogadását jelenti._

_Minden, a szerzőknek és a szerkesztőknek a hufilterrel kapcsolatosan beküldött anyag (levél, szöveg, kép, szűrőszabály stb.) a szűrő aktuális licencelésével megegyező licenc alatti közzétételnek minősül._

_Mindennemű garancia, szavatosság, jótállás kizárva. Az előzetes értesítés nélküli változtatás joga fenntartva._

_A szerkesztők és közreműködők törvénytisztelő állampolgárok, munkájukat a legnagyobb körültekintéssel végzik abban a tekintetben, hogy az ne sértsen semmilyen hatályos törvényt vagy jogszabályt, és ilyen kérdésekben nyitottak a békés vitarendezésre. Esetleges jogi észrevételt a karbantartói elérhetőségeken vagy a Github-on lehet jelezni, a sérteni vélt joghely pontos megjelölésével (tehát konkrétan megadni hogy mely tevékenység milyen módon vélhető hogy pontosan melyik törvény vagy jogszabály melyik részét sérti). Minden ilyen bejelentés megvizsgálásra és publikálásra kerül, és törvénysértő magatartás esetén a karbantartók teljes mértékben elkötelezettek a jogszerű helyzet és viselkedés mielőbbi és teljes körű visszaállítására._
