# NovaCore

**Magyar nyelvű RP-keretrendszer · Storm-Dev6 · v0.21**

[A prototípus](#a-prototípus) · [Működés](#hogyan-működik) · [A fejlesztőről](#a-fejlesztőről)

![A NovaCore látványterve esti Duna-parttal, a táska, a jármű és a munka paneljével](docs/images/novacore-concept.png)

*AI-val készített látványterv a tervezett játékbeli felületről. A jelenlegi, böngészőben futó prototípus képernyőképei lent láthatók.*

## Mi a NovaCore?

A NovaCore egy önálló fejlesztésű szerepjátékos keretrendszer. Azt építem meg benne, ami két játékos közös történetéhez a háttérben szükséges. Ha Anna eladja az autóját Bélának, a pénznek, a kulcsoknak és a csomagtér tartalmának ugyanazt a történetet kell követniük.

A jelenlegi változatban egy számítógépen, két böngészőlapon próbálhatod ki mindkét játékos szerepét. A játékbeli mozgást és a járművek közelségét a program szimulálja. A próbához nincs szükség telepített játékra.

> **Fejlesztői prototípus.** A NovaCore jelenleg helyi tesztkörnyezet. A FiveM-, GTA VI- és más játékplatformokhoz való csatlakozás még nincs megvalósítva. A platformválasztás nyitott.

## A prototípus

Az alábbi két kép egyetlen adásvétel két oldalát mutatja. Anna 1200 kreditért kínálja a NOVA-1-et. Béla az árat, a rakományt és a lejáratot is ellenőrizheti. Jóváhagyás után Annának 6200, Bélának 3800 kreditje marad. Az autóhoz tartozó régi kulcsok érvényüket vesztik.

| Anna ajánlata az asztali nézetben | Béla képernyője mobilméretben |
| --- | --- |
| ![Az eladó visszavonhatja a NOVA-1 ajánlatát](docs/images/elado.png) | ![A vevő ellenőrizheti az árat és a rakományt](docs/images/vevo.png) |

*A 0.21-es prototípus tényleges képernyőképei. A két nézet ugyanazt az ajánlatot mutatja.*

## Hogyan működik?

```mermaid
flowchart TD
    A["Böngésző · Anna és Béla"] --> B["Helyi webes átjáró"]
    B --> C["TCP-kiszolgáló"]
    C --> D["Munkamenet és karakterjogok"]
    E["Konzol"] --> D
    D --> F["NovaCore · gazdaság, tárgyak, cégek, járművek"]
    F --> G[("SQLite · helyi adatok")]
    F -. "közös szabályok és külön tesztek" .-> H[("PostgreSQL · tesztkörnyezet")]
    I["Tervezett játékadapter"] -. "későbbi kapcsolat" .-> D
```

A böngésző elküldi a játékos szándékát. A kiszolgáló a kapcsolathoz tartozó karaktert használja. A járműmodul ellenőrzi a tulajdonost, a címzettet, az árat és az ajánlat érvényességét. Ha közben valaki megváltoztatta a rakományt, az eladónak új ajánlatot kell küldenie.

A fizetés és a tulajdonosváltás közös adatbázis-tranzakcióban történik. Ha a bizonylat mentése meghiúsul, a pénzmozgás is visszagördül. Ugyanannak a sikeres kérésnek az ismétlése az eredeti bizonylatot adja vissza.

A célom, hogy a játékspecifikus hívások később külön adapterbe kerüljenek. A Lua egy lehetséges irány. A jelenlegi magot TypeScriptben fejlesztem, Node.js környezetben.

## Fejlesztési állapot

A 0.21-es változatban már kipróbálható a karakterkezelés, a bolt, a bank, a tárgycsere, a munkavállalás, a céges bérlista, a számlázás és a jármű-adásvétel. A következő feladat a garázs és a járműkiadás kezelése.

A 20 szakaszos fejlesztési terv alapján a készültséget 53%-ra becsülöm. A helyi és adatbázistesztek összesen 164 sikeres eredményt adtak a tesztcsoportokkal együtt. A tényleges játékhoz való csatlakozás és a nyilvános szerver üzemeltetése még hátravan.

Ez a repó a projektet és az eddigi eredményeket mutatja be. A forráskódot és a futtatható prototípust nem tartalmazza.

## A fejlesztőről

**Storm-Dev6** vagyok. Több mint 13 éve fejlesztek, kizárólag autodidakta módon tanultam programozni. A NovaCore-t saját, független projektként építem. A dokumentációban azt is megmutatom, hogyan lehet egy-egy szabály működését kipróbálni és ellenőrizni.

Nem dolgozom sem a FiveM csapatának, sem a Rockstar Gamesnek. A NovaCore egyiküknek sem hivatalos projektje. A nevüket kizárólag a lehetséges kapcsolódási pontok és a projekt határainak bemutatására használom.
