&nbsp;
<p align="center">
  <img src="https://raw.githubusercontent.com/hufilter/hufilter/master/assets/hufilter_logo.png" width="350px" alt="hufilter" />
</p>

# Köszöntünk a hufilter wiki oldalán!

## For non-hungarian speakers
This is a filter list for Adblock Plus for mostly hungarian sites. Probably not useful for you :) However you can try to reach the team in english, too.

## Mi a hufilter?
A hufilter egy közösségi projekt, melynek célja egy olyan adblock szűrőlista létrehozása és karbantartása, amely arra készült, hogy a magyar nyelvű weboldalakról eltávolítsa a hirdetésket, az irritáló elemeket, valamint a különböző nyomkövető eszközöket. A hufilter technikailag egy szöveges szűrőszabály lista, amit egy reklámblokkoló tud felhasználni arra, hogy bizonyos elemek (pl. reklámok, trackerek, stb) megjelenését vagy funkcionalitását letiltsa a megtekintett oldalakon.

### Milyen hufilter változatok vannak?

Jelenleg az alábbi hirdetésblokkolókat támogatjuk:
* ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://getadblock.com/) ([Feliratkozás](https://subscribe.adblockplus.org?location=https%3A%2F%2Fraw.githubusercontent.com%2Fhufilter%2Fhufilter%2Fmaster%2Fhufilter.txt&amp;title=hufilter))
* ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://adblockplus.org) ([Feliratkozás](https://subscribe.adblockplus.org?location=https%3A%2F%2Fraw.githubusercontent.com%2Fhufilter%2Fhufilter%2Fmaster%2Fhufilter.txt&amp;title=hufilter))
* ![](https://i.ibb.co/MskKKGZ/ublock.png) [uBlock Origin](https://github.com/gorhill/uBlock) ([Feliratkozás](https://subscribe.adblockplus.org?location=https%3A%2F%2Fraw.githubusercontent.com%2Fhufilter%2Fhufilter%2Fmaster%2Fhufilter-ublock.txt&amp;title=hufilter))
* ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard](https://adguard.com) ([Feliratkozás](https://subscribe.adblockplus.org?location=https%3A%2F%2Fraw.githubusercontent.com%2Fhufilter%2Fhufilter%2Fmaster%2Fhufilter-adguard.txt&amp;title=hufilter))
* ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://adblockultimate.net/) ([Feliratkozás](https://subscribe.adblockplus.org?location=https%3A%2F%2Fraw.githubusercontent.com%2Fhufilter%2Fhufilter%2Fmaster%2Fhufilter.txt&amp;title=hufilter))

DNS szűrés:
* ![](https://i.ibb.co/qmmnw2Q/pihole.png) [Pi-hole](https://pi-hole.net/) ([Szűrő link](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-dns.txt))
* ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) ([Szűrő link](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-dns.txt))
* ![](https://i.ibb.co/9YZqry9/rethinkdns.png) [RethinkDNS](https://github.com/celzero/rethink-app)

## Picit a reklámblokkolókról

Többféle reklámblokkoló program létezik, az alábbi fejezetben segítünk ezeken nagyjából eligazodni.

- Rendszerszintű blokkolók:
  - Ezek a programok operációs rendszer szinten blokkolják a reklámokat. A nagy előnyük, hogy nincsenek kiszolgáltatva a böngésző API-jának, ezáltal gyorsabbak is, valamint nem csak az adott böngészőt képesek szűrni, hanem a rendszeren futó valamennyi programot is (pl. mobilon az alkalmazásokon belül blokkolhatók hirdetések, vagy Windowson a Steam browseren belül).
  - Példák:
     - ![](https://i.ibb.co/GvrHNW6/win.png) Windows
       - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard for Windows](https://adguard.com/en/adguard-windows/overview.html) (fizetős)
       - ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://adblockultimate.net/windows) (fizetős)
     - ![](https://i.ibb.co/8XKrwts/apple.png) Mac
       - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard for Mac](https://adguard.com/en/adguard-mac/overview.html) (fizetős)
     - ![](https://i.ibb.co/8XKrwts/apple.png) iPhone (iOS)
       - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard for iOS](https://adguard.com/en/adguard-ios/overview.html) (fizetős)
       - ![](https://i.ibb.co/v1Z8GMv/ios-adblock.png) [AdBlock for iOS](https://apps.apple.com/hu/app/adblock/id691121579?l=hu) (fizetős, ne keverd a sima AdBlock-kal)
     - ![](https://i.ibb.co/YcyHhHg/android.png) Android
       - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard for Android](https://adguard.com/en/adguard-android/overview.html) (fizetős)
       - ![](https://i.ibb.co/d7BM7X9/blokada.png) [Blokada](https://blokada.org/)
       - ![](https://i.ibb.co/xgwM72L/ytvanced.png) [YouTube Vanced](https://vancedapp.com/) (egy módosított YT app, amiben nincs reklám)
- Böngésző kiegészítők:
  - Ezek a reklámblokkolók kiegészítőként szolgálnak egy adott böngészőhöz (pl. Chrome vagy Firefox). Szépen teszik a dolgukat, szinte mindegyik ingyenes, azonban csak az adott böngészőben működnek és ezáltal ki is vannak szolgáltava annak, aki az adott böngészőt fejleszti (pl. Google).
    - Példák:
      - ![](https://i.ibb.co/gg324Kw/chromium.png) Chromium alapú böngészőkhöz (ilyen pl. a Google Chrome, Edge, Opera, stb.):
        - ![](https://i.ibb.co/MskKKGZ/ublock.png) [uBlock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm?hl=hu)
        - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard](https://chrome.google.com/webstore/detail/adguard-adblocker/bgnkhhnnamicmpeenaelnjfhikgbkllg?hl=hu)
        - ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://chrome.google.com/webstore/detail/adblocker-ultimate/ohahllgiabjaoigichmmfljhkcfikeof?hl=hu)
        - ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://chrome.google.com/webstore/detail/adblock-plus-free-ad-bloc/cfhdojbkjhnklbpkdaibdccddilifddb?hl=hu)
        - ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://chrome.google.com/webstore/detail/adblock-%E2%80%94-best-ad-blocker/gighmmpiobklfepjocnamgkkbiglidom?hl=hu)
      - ![](https://i.ibb.co/3cg785T/firefox.png) Firefoxhoz és Firefox alapú böngészőkhöz:
        - ![](https://i.ibb.co/MskKKGZ/ublock.png) [uBlock Origin](https://addons.mozilla.org/hu/firefox/addon/ublock-origin/)
        - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard](https://addons.mozilla.org/hu/firefox/addon/adguard-adblocker/)
        - ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://addons.mozilla.org/hu/firefox/addon/adblocker-ultimate/)
        - ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://addons.mozilla.org/hu/firefox/addon/adblock-plus/)
        - ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://addons.mozilla.org/en-US/firefox/addon/adblock-for-firefox/)
        - ![](https://i.ibb.co/C05vvsr/fbcontainer.png) [Facebook Container](https://addons.mozilla.org/hu/firefox/addon/facebook-container/)  (ezt ajánlott telepíteni a reklámblokkoló mellé)
- Hálózati szintű blokkolók:
  - Ezek a blokkolók hálózati szinten működnek (pl. a router szintjén, vagyis hatással vannak minden eszközre, ami az adott routerhez kapcsolódik). Segítségükkel a különböző reklámszerverek, trackerek tilthatók le. Hátrányuk, hogy ezek csak "durva" szűrésre képesek, és nem tudnak úgynevezett kozmetikai szűrést végrehajtani, tehát pl. egy weboldalról kivenni a hirdetés üresen maradt helyét, ezen kívül nem képesek blokkolni azokat a szkripteket, amelyek a hirdetésblokkolót detektálni tudják, stb. Ha lehetséges, ajánlott mellettük használni a korábbiakban említett rendszerszintű vagy böngészőbővítmény verziókat is (ezeket az adott eszközökre kell telepíteni), amik a finomabb szűréseket, módosításokat is el tudják végezni, így végeredményében a blokkolás minősége is sokkal jobb lesz.
  - Példák:
     - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard DNS](https://adguard.com/en/adguard-dns/overview.html)
     - ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)
     - ![](https://i.ibb.co/qmmnw2Q/pihole.png) [Pi-hole](https://pi-hole.net/)

- Mobiltelefonok célszerű beállítása:
  - Lehetőség szerint rendszerszintű/hálózatszintű blokkolást is használj mobilhoz.
  - A mobilos Firefox támogatja a kiegészítőket, így az előbb felsorolt kiegészítők telepíthetők hozzá.
  - Használj olyan böngészőt, ami blokkolja a reklámokat, pl. Opera, Brave.
  - Módosított program használata, pl. Androidra ilyen a [YouTube Vanced](https://vancedapp.com/), amiben nincs reklám.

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

## Köszönetnyilvánítás
A [GitHub közreműködőkön](https://github.com/hufilter/hufilter/graphs/contributors) kívül az alábbi személyek járultak hozzá (a GitHub előtt a szűrőben voltak közvetlenül listázva):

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
