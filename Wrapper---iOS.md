Wrapper na komunikaci se čtečkami je pro platformu iOS poskytován prostřednictvím dependency manageru cocoapods formou několika hlavních protokolů ve dvou podech. 
* `ReaderConnectionServiceProtocol`, `ReaderConnectionServiceDelegate` a `SmartCardReaderProtocol` a jiné, méně podstatné protokoly, které jsou součástí `ReaderConnectionWrapper` podu
* `ProvidingCardConnection`, který patří `CardConnectionWrapper` podu

# Integrace
Pro integraci těchto podů do projektu postačí v cílové aplikaci inicializovat cocoapods pomocí pod init a pak do odpovídajícího Podfile vložit tyto řádky:
```
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/Ministerstvo-vnitra/EOP_iOS_podspecs.git'

target <target_závislý_na_komunikaci_s_čtečkami> do     
pod ‘ReaderConnectionWrapper' 

target <target_závislý_na_komunikaci_s_kartovým_čipem> do   
    pod ‘CardConnectionWrapper' 
```

Pozn: `ReaderConnectionWrapper` ve své implementaci vyžaduje (je závislý na) `CardConnectionWrapper`. Proto při přidání `ReaderConnectionWrapper` už nemusíme specifikovat i `CardConnectionWrapper`. 

## Popis protokolu `SmartCardReaderProtocol`
Tento protokol reprezentuje čtečku a její atributy. Využívá se v `ReaderConnectionServiceProtocol` jako parametr většiny metod a také v `ReaderConnectionServiceDelegate`, kde je jako parametr metod předán pro implementující třídy. Tomuto protokolu se přizpůsobují (z angl. conforms) všechny implementace čteček.

Obsahuje tyto hlavní atributy:
* `name` - jméno čtečky (poskytované z 3rd party čtečkového SDK)
* `model` - model čtečky (poskytované z 3rd party čtečkového SDK)
* `lastSeen` - datum posledního připojení čtečky
* `batteryStatus` - stav baterie čtečky
* `state` - stav připojení čtečky (enum popsán v swiftdocu)

Implementačne zajímavé jsou především tyto atributy (jsou odvozeny od stavu připojení čtečky, tedy `state`):
* `cardConnectionProvider` - vrátí instanci implementující `ProvidingCardConnection` pokud je k dispozici, tzn. karta je správne vložená do zařízení a delegát informoval prostřednictvím `didInsertCard` o vytvoření této (`ProvidingCardConnection`) instance. V opačném případě vrací `nil`.
* `isConnected` - vrátí `true` v případě, že je čtečka připojená k iOS zařízení a tedy i ke své správcovské službě (služba je service, kterého atribut manufacturer je zhodný s atributem `manufacturer` čtečky, atribut `manufacturer` je sdílen přes protokol `Manufactured`). Tedy čtečka výrobce XYZ bude vždy patřit servisu XYZ, nikoli ABC.

## Popis protokolu `ReaderConnectionServiceProtocol`
`ReaderConnectionServiceProtocol` reprezentuje servis, který dokáže komunikovat s nějakou čtečkou (instance implementující `SmartCardReaderProtocol`) 

Jeho atributy jsou:
* `delegate: ReaderConnectionServiceDelegate` - delegát pro daný servis
* `knownReaders` - seznam všech čteček, které byli někdy spojeny s daným servisem. Aktualizován za běhu, tzn. v okamžiku, kdy je připojena nová čtečka, bude se nacházet i v tomhle seznamu (obsahuje i odpojené čtečky).

Metody:
* `connect(reader:)` - pokusí se připojit danou čtečku. V případě, kdy bude k službě už nějaká čtečka připojená, služba nejdříve interně zavolá na připojenou čtečku `disconnect(reader: připojenáČtečka)` a následně se pokusí připojit k nové. Volaní této metody jinde než v delegátní metodě `didDiscover(knownReader:)` není definováno.
* `disconnect(reader:)` - odpojí čtečku od služby je-li k ní připojena
* `pair(reader: SmartCardReaderProtocol)` - pokus o spárování čtečky. Volaní této metody jinde než v delegátní metodě `didDiscover(newReader:)` není definováno.
* `unpair(reader:, onCompletion:)` - odpáruje danou čtečku (jestli je připojená tak se volá i `disconnect(reader:)`) a zmizí i s atributu `knownReaders`, parameter `onCompletion` je volán v momentu, kdy se operace odpárování dokončí (typicky 0-0.5s).  V případě, že je potřeba ji znovu použít je vyžadováno její opětovné spárování. Tzn. znovu vyhledat pomocí metody `scanReadersForPairing()` a po jejim nalezení opětovného spárování pomocí metody `pair(reader:)`.
* `scanReadersForPairing(untilStopped:)` - začne vyhledávání nových čteček (tedy všechny, které se nenachází v atributu `knownReaders`), v případě nalezení je volána delegátní metoda `didDiscover(newReader:)`
* `scanReadersForConnecting(untilStopped:)` - začne vyhledávání známých čteček (tedy jenom ty, které se nachází v atributu `knownReaders`), v případě nalezení je volána delegátní metoda `didDiscover(knownReader:)`
* `stopScanning()` - vypne jakékoliv scanování (vyhledávání čteček). Tato funkce se interně zavolá po úspěšném připojení ke čtečce, tedy tesně před zavoláním `didPairWith` nebo `didConnect`, takže není nutno ji v těchto metodách volat znovu. 

K protokolu `ReaderConnectionServiceProtocol` taky patří specifičtejší protokol `SpecificReaderConnectionServiceProtocol`, který vyžaduje (dědí) `ReaderConnectionServiceProtocol` a taky `Manufactured`. Tento protokol implementují všechny skutečné čtečkové služby, které mají nějakého výrobce (v našem případě Gemalto, ACS a Feitian). Tento protokol je méňe obecný a v metodách namísto protokolu `SmartCardReaderProtocol` interně využívá už danou implementaci `SmartCardReaderProtocol`. 

Pozn: `SpecificReaderConnectionServiceProtocol` je zde zmíněn zejména proto, aby jeho nalezení někoho při implementaci nezmátlo (tedy není nutné ho nijakým přímým způsobem využívat). 

## Popis protokolu `ReaderConnectionServiceDelegate`
Třídy implementující protokol `ReaderConnectionServiceDelegate` jsou schopné být delegátem v `ReaderConnectionServiceProtocol`. Tedy implementace tohoto protokolu je určena pro čtenáře této dokumentace. 

Metody ReaderConnectionServiceDelegate:
* `didConnect(reader:)` - metoda je volána v případě úspěšného připojení ke čtečce (připojení předchází volání `connect(reader:)`). Parametr reader je čtečka, ke které se připojila služba.
* `didDisconnect(reader:)` - metoda je volána v případě, že se spojení se čtečkou přeruší (vypne se bluetooth, vypne se čtečka nebo se zavolá `disconnect(reader:)`). Parametr reader je čtečka, která byla odpojena od služby.
* `didUpdate(service:, state:)` - metoda je volána v případě zapnutí/vypnutí uživatelského (systémového) Bluetooth. Parametr `state` označuje nový stav služby  (`active` v případě zaplého BT / jinak `inactive`)
* `didPairWith(reader:, connected:)` - metoda je volána, když se službě podaří spárovat se čtečkou. Parametr `reader` je čtečka, se kterou se služba spárovala, `connected` určuje, jestli je čtečka taky hned po spárování i připojena. Metodě předchází volání `pair(reader:)`).
* `didDiscover(newReader:)` - metoda je volána v případě, že služba vyhledává čtečky na spárování (je na něm zavolána metoda `scanReadersForPairing()`) a nalezená čtečka nebyla ještě spárována. 
* `didDiscover(knownReader:)` - metoda je volána když služba objeví známou čtečku (byla už někdy se službou spárována, tedy nachází se v `knownReaders`) 
* `didUpdate(knownReaders:)` - metoda je volána když služba změní stav atributu `knownReaders` (připojení, odpojení čtečky, spárování, odpárování…)
* `didInsertCard(connection:, on reader:)` - metoda je volána když se do připojené čtečky vloží čipová karta a zdaří se s ní navázat spojení. Parametr `connection` je typu `ProvidingCardConnection`, tedy lze na něm volat odpovídající metody. Zároveň je atribut `state` parametru reader nastaven na `.connected(connection)`, tedy jedná se o tu samou instanci implementace `ProvidingCardConnection`. Tato metoda je volána i v případě, že nově připojená čtečka již má v sobě vloženou nějakou kartu (tedy není potřeba ji ze čtečky fyzicky vyjmout a vložit nazpět)
* `didRemoveCard(on reader: SmartCardReaderProtocol)` - metoda je volána v případě, že je ze čtečky vyjmuta čipová karta.

Pozn: metody `didDiscover(<knownReader | newReader>:)` jsou volány jenom jednou za “vyhledávací session”, po zavolání `stopScanning()` a dalším `scanReadersFor<Pairing | Connecting>()` bude `didDiscover(:)` zavoláno znovu, jestliže byla fyzická BT čtečka zapnutá po celou dobu.

Pozn. č. 2: všechny delegátní metody jsou volitelné (optional), tedy jejich implementace není vyžadována pro přizpůsobení se (conformance) protokolu `ReaderConnectionServiceDelegate`

Pro správné fungování oznamování delegátních metod je důležité nastavit atribut `delegate` pro službu, o které chceme dostávat informace.
```
import ReaderConnectionWrapper

class ReaderConnectionServiceDelegateImpl: ReaderConnectionServiceDelegate {
// definice vsech potrebnych metod protokolu 
…
// konec definic
}

// 
service.delegate = ReaderConnectionServiceDelegateImpl()
//
```

## Popis protokolu `ProvidingCardConnection`
Protokolu `ProvidingCardConnection` se přizpůsobují (conform) třídy, které dokážou komunikovat s čipem na kartě. 

Implementují (poskytují) tyto metody:
* `send(apdu: Data) -> CardResponse` - metoda pošle na čipovou kartu `apdu` z parametru (tato operace je synchronní, tedy blokující, typicky 0-0.3s)
    * typ návratové hodnoty funkce je výčtový typ `CardResponse`, který nadobývá dvou hodnot:
        * `CardResponse.recieved(data: Data)` - komunikace proběhla úspěšně, v parametru `data` se nachází odpověd z karty.
        * `CardResponse.communicationFailed(CustomStringConvertible)` - v případě, že došlo k nějaké chybě v komunikaci s čipem na kartě. Tato chyba je popsána řetezcem v associated value tohoto případu (case). Správa je výhradně určena pro čtenáře tohoto dokumentu, tedy ne pro uživatele aplikace. 
* `getATR() -> CardResponse` - metoda vrátí ATR (answer to reset) vložené karty.
    * návratová hodnota je stejná jako při metodě `send(apdu:)`. V případu `.recieved(data:)` se v data nachází ATR karty.
* `reset() -> ResetResponse` - metoda provede hard reset čipové karty
    * typ návratové hodnoty funkce je výčtový typ `ResetResponse`, který nadobývá dvou hodnot:
        * `ResetResponse.success` - v případě, že operace hard resetu proběhla úspěšně.
        * `ResetResponse.communicationFailed(CustomStringConvertible)` - v případě nějaké chyby.

