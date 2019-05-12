### 12/5
Vad har jag gjort idag?
* Lade till media query för desktop (anpassad tillmin dator för att göra det lättare att jobba med den)
* Ändrade höjd på header-taggen, skapade ett grid för body-taggen
* Tog bort menyn som finns på mobile genom att sätta display:none och lade till en meny på vänster sida som visas konstant
* Satte display:none på flera klasser, t.ex fade-layer, videocontainer, infobox
* Skapade klassen "videocontainer-desktop" och hade samma klasser inuti den som videocontainer
* Lade till media query för tablet
* Tog bort img-taggen med hjälp av display:none
* Ändrade margin-left på klassen "menu" så den hamnade i mitten av tabletsidan
* Skapade text.html + boiler plate och länkade ihop den med css
* Lade till typografiskt innehåll i text.html, såsom listor och paragrafer, med hjälp av taggar (h3, ul, p, etc.)
* Lade till pseudoklass för element i desktop-versionen med media query
* Definierade och kommenterade koden i css

Vad hade jag för problem?
* Menyn på desktop hamnade utanför skärmen så ändrade från display: sticky till display: fixed och satte padding-top: 70px för att all text skulle synas
* På desktop-versionen var sidan uppdelad i två och hade för många "videocontainer-desktop". Upptäckte att detta berodde på att jag råkat sätta klassen "video" på två ställen i htmldokumentet.
* Efter att jag satte display: none på alla klasser och element jag inte ville skulle synas på mobile, respektive desktop, upptäckte jag att det inte räckte med att skriva klassen igen i css och ändra innehåll, såsom höjd, bredd m.m. Insåg att jag var tvungen att sätta display: ... för att få fram dem. Detta resulterade i att jag satte display: block eller flex på de flesta av klasserna. Känner inte till ett bättre sätt för att få det att fungera. 


### 11/5
Vad har jag gjort idag?
* Fixade problemet med kolumnerna när jag insåg att jag hade glömt sätta display: grid på headern
*Lade till material icons i de olika "menubuttons"-klasserna och med hjälp av justify-content: space-around hamnar de rätt oavsett var man öppnar sidan, gjorde de sedan till länkar med hjälp av a-taggar i html
* Skapade klassen "videocontainer" och ytterligare några klasser inuti den + stylade dem i css för att skapa innehåll på sidan
* Skapade main.js och kopierade in kod från mitt förra projekt till menyn
* Länkade ihop main.js och index.html
* Genom att titta på koden till min förra meny skrev jag en ny i html och css
* Stylade menyn och ändrade font och font-size på texten i klassen ".menuitems" med hjälp av google fonts
* Skapade profile.html och boilerplate, länkade ihop med css
* Lade till en GIF på profile.html och en länk tillbaka till index.html
* Använde photoshop för att redigera bilder, både utseende och storlek. Använde mig utav lager för att inte förstöra orginalbilden och för att kunna ta bort saker lätt om jag inte blev nöjd. Bildbeskar även bilderna för att få dem att passa in i måtten i klassen "thumbnail"
* Ändrade font på texten i klassen "text"

Vad hade jag problem med?
* Kom inte ihåg hur lager fungerade så kollade på en yt-video för att förstå (https://www.youtube.com/watch?v=AdirloN71N0)
* Visste inte hur man la till en bild ovanpå en bild så tittade på en yt-video (https://www.youtube.com/watch?v=SNCvkpeYHe0)
* Hade problem med att få fram menyn, fade-layer, etc. och insåg tillslut att jag hade glömt länka ihop main.js med index.html
* Klassen "menu" visades inte, endast fade-layer visades när jag tryckte på knappen. Löste detta genom att sätta 'regeln' !important på klassen "show". (Inte den bästa lösningen eftersom det kan förstöra när flera jobbar på samma projekt men det fungerade nu)


### 9/5
Vad har jag gjort idag?
* Jag övergav min förra idé och kom på en ny
* Skissade min nya idé för både mobile och desktop
* Raderade allt i css och signs.html
* Började koda och lade till boiler plate i html
* Försökte göra en header men misslyckades med det jag ville

Vad hade jag problem med?
* Försökte skapa fyra kolumner med grid men fick det inte att fungera

Vad ska jag göra nästa gång?
* Försöka fixa gridproblemet och fortsätta på min header.



###25/4
Vad har jag gjort idag?
* Jag tänkte ut vilken typ av sida jag ska göra
* Skapade index.html och main.css och länkade ihop dem
* Ändrade storlek på en bild och lade sedan till den i css som bakgrund
* Skapade signs.html

Vad gick bra?
* Jag kom på hur sidan ska se ut

Vad hade jag problem med?
* Jag kom inte på vad skillnaden mellan mobil- och desktopversionen ska vara

Vad ska jag göra nästa gång?
* Börja skissa sidorna
* Skapa ett "skelett" i html samt css