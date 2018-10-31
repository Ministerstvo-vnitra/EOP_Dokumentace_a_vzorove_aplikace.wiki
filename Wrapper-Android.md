Modul wrapper je v rámci Android distribuován jako aar knihovna, která je dostupná jak v git projektu tak i v jcenter repozitáři. Modul lze do aplikace přidat vložením do dependencies bloku v `build.gradle` souboru:

V rámci integrace připojení k čtečkám do aplikace je potřeba použít následující rozhraní:
* `Pairing` rozhraní definující proces párování se čtečkou.
* `ReaderConnectionManager` rozhraní definující vyhledávání spárovaných čteček a připojení ke konkrétní čtečce.
* `CardReader` rozhraní definující funkcionalitu připojené čtečky.
* `CardConnection` rozhraní definující komunikaci s vloženou kartou.

Zároveň je v rámci modulu Wrapper definován objekt `Reader` popisující čtečku a její charakteristiky (název, MAC adresa, přezdívka).

## Popis rozhraní `Pairing`
Rozhraní definující párování s čtečkou. Rozhraní definuje následující metody:
* `startSearching(@NonNull OnSearchListener listener)` - metoda sloužící k nalezení doposud nespárovaných čteček. Výsledky metody jsou propagovány skrze `OnSearchListener` obsahující callback metody `onEnableBluetoothAdapter()`, která je navrácena není-li zapnuté bluetooth a `onReaderFound(Reader device)` vracející nalezené nespárované čtečky v okolí.
* `stopSearching()` - metoda zruší probíhající vyhledávání nespárovaných čteček.
* `pairWithReader(@NonNull Reader reader, @NonNull OnPairWithReaderListener pairingListener)` - metoda sloužící ke spárování čtečky nalezlé pomocí metody `startSearching()`, výsledek metody je propagován skrze `OnPairWithReaderListener` obsahující callback metody pro úspěch `onReaderPaired(Reader reader)` a chybu `onError(@NonNull Exception e)`.
* `unpairReader(@NonNull Reader reader)` - metoda sloužící k odpárování spárované čtečky. Pro další použití této čtečky je potřeba ji znovu spárovat.
* `getPairedDevices()` - metoda sloužící k získání seznamu spárovaných zařízení.
* `changeDeviceName(@NonNull Reader reader, @NonNull String newName)` - metoda sloužící k nastavení přezdívky (nickname) čtečky.
* `finalizePairing()` - metoda sloužící k uvolnění zdrojů potřebných pro párovací proces.

Inicializace je závislá od konkrétní čtečky (popsáno v kapitole [Čtečky](Čtečky-Android)).

## Popis rozhraní `ReaderConnectionManager`
Rozhraní definující metody pro vyhledávání spárovaných čteček a pro připojení ke konkrétní nalezené čtečce. Pro integraci do aplikace je potřeba použít následující metody:
* `startScanningForPairedDevice(@NonNull OnPairedReaderFoundListener listener)` - metoda sloužící k zahájení procesu vyhledávání spárovaných čteček. Nalezené čtečky jsou vraceny skrze `OnPairedReaderFoundListener` obsahující callback metody `onEnableBluetoothAdapter()`, která je navrácena není-li zapnuté bluetooth a `onPairedReaderFound(Reader device)` vracející nalezené spárované čtečky v okolí.
* `stopScanningForPairedDevice()` - metoda sloužící k zastavení procesu vyhledávání.
* `connectReader(@NonNull Reader reader, @NonNull ReaderStatusListener readerStatus)` - metoda zastaví vyhledávání a pokusí se připojit ke zvolené čtečce, informace o úspěšném připojení či chybě jsou propagovány skrze `ReaderStatusListener`, který je popsán níže. 
* `getReader()` - metoda sloužící k získání instance připojené čtečky. Pokud není connect úspěšný, vrací `null`. Tato metoda je zastaralá (z angl. deprecated).
* `getAvailableReaderList()` - metoda sloužící k získání seznamu nalezených čteček metodou `startScanningForPairedDevice()`, list nalezených je při každém spuštění vynulován.
* `getPairedDevices()` - metoda sloužící k získání seznamu spárovaných zařízení.
* `release()` sloužící k uvolnění zdrojů potřebných pro vyhledávání a připojení k čtečkám a zároveň i odpojení čtečky (pokud je aktivní).

Inicializace je závislá od konkrétní čtečky (popsáno v kapitole [Čtečky](Čtečky-Android)).

### Popis rozhraní ReaderStatusListener
Listener definující stav připojení čtečky a karty. Listener obsahuje následující callback metody:
* `onReaderConnected(@NonNull CardReader readerInstance)` - metoda signalizuje úspěšné připojení k zařízení, instance `CardReader` umožňuje volat metody čtečky. 
* `onReaderNotFound()` - metoda signalizuje, že skenování neproběhlo úspěšně. Čtečka nebyla nalezena nebo se k ní nedalo připojit.
* `onReaderDisconnected(@NonNull Reader reader)` - metoda signalizuje odpojení čtečky. V tento moment by se měla vynulovat instance získána v `onReaderConnected` (funkcionalita čtečky již není dostupná).
* `onCardInserted()` - metoda signalizuje vložení karty do čtečky. V tento okamžik je možné volat metody týkající se zasílání Apdu příkazů na kartu. 
* `onCardRemoved()` - metoda signalizuje vyjmutí karty ze čtečky. V tento okamžik by se mělo zastavit zasílání APDU příkazů na kartu, jelikož není dostupná. 
* `onCardUnknownState()` - metoda signalizuje vložení neznámého objektu do čtečky. Karta nebyla rozpoznána.
* `onError(@NonNull Exception e)` - metoda signalizuje chybu v SDK. Popis chyby je specifikován ve výjimce.

## Popis rozhraní `CardReader`
Rozhraní poskytující funkcionalitu připojené čtečky. Rozhraní definuje následující metody:
* `isCardInserted(@NonNull OnCardStateListener listener)` - metoda sloužící k získání stavu karty. Výsledek je propagován skrze `OnCardStateListener` obsahující callback metody pro získání stavu karty v případě úspěchu `onCardInserted(boolean state)` a v případě chyby `onFailure(@NonNull Exception e)`.
* `isConnected()` - metoda sloužící ke kontrole připojení ke čtečce.
* `getBatteryLevel(@NonNull OnBatteryLevelListener listener)` - metoda sloužící k získání úrovně baterie čtečky. Výsledek je propagován skrze `OnBatteryLevelListener` obsahující callback metody pro získání úrovně baterie `onBatteryLevel(int value)` v případě úspěchu a nebo chybu `onFailure(@NonNull Exception error)`. Ne všechny čtečky obsahují tuto funkci. Feitian signalizuje stav baterie LED diodou na zařízení, ACS poskytuje pouze 2 stavy, vysoká úroveň baterie signalizována jako `90`, nízká `10`.
* `getCardProvider()` - metoda sloužící k získání instance `CardConnection` rozhraní, které definuje komunikaci s kartou. Rozhraní `CardConnection` je popsáno níže.
* `disconnectReader()` - metoda sloužící k odpojení čtečky a uvolnění zdrojů. 

### Popis rozhraní `CardConnection`
Pro práci s podpisovým SDK je zapotřebí získat instanci `CardConnection` rozhraní, které zprostředkovává komunikaci s kartou. Díky tomuto není podpisové SDK závislé na konkrétní implementaci čtečky/zařízení. Rozhraní definuje základní metody, které je potřeba implementovat pro správné fungování SDK. Implementaci tohoto rozhraní je možné získat z instance `CardReader` pomocí volání `getCardProvider()`. Rozhraní definuje následující metody:
* `sendAPDU(@NonNull byte[] command)` - metoda sloužící k zaslání APDU příkazu na kartu. Výsledek volání obsahuje buďto pole bytů minimální délky 2 nebo chybu ve formě `Exception` obsahující specifickou chybu zařízení.
* `getAtr()` - metoda sloužící k získání ATR karty. 
* `reset()` - metoda sloužící k vynulování stavu karty. Implementace této metody se může lišit, ale většinou se jedná o přerušení napájení na krátkou chvíli (PowerOff a PowerOn operace), díky kterým může dojít i notifikace `onCardRemoved()` a `onCardInserted()`.

## Flow práce se čtečkami
* Párování
  * inicializace párovacího API (popsáno v kapitole 3.2)
    * začátek vyhledávání pomocí `startSearching` metody
      * párování se čtečkou pomocí `pairWithReader` metody
      * ukončení vyhledávání pomocí `stopSearching` metody
    * získání seznamu spárovaných čteček pomocí `getPairedReaders` metody
      * smazání spárovaného zařízení pomocí `unpairReader` metody
      * změna jména zařízení pomocí `changeDeviceName`  metody
  * uvolnění prostředků API pomocí `finalizePairing` metody
* Připojení ke čtečce
  * inicializace connection API (popsáno v kapitole 3.2)
    * začátek vyhledávání pomocí `startScanningForPairedDevice` metody
      * připojení ke čtečce pomocí `connectReader` metody
        * práce se čtečkou viz. další blok
      * ukončení vyhledávání pomocí `stopScannignForPairedDevice` metody
      * získání seznamu již nalezených čteček pomocí `getAvailableReaderList` metody
    * získání seznamu již spárovaných čteček pomocí `getPairedReaders` metody
  * uvolnění prostředků a případné odpojení od čtečky pomocí `release` metody
* Práce se čtečkou po zavolání metody `connectReader`
  * reakce na notifikaci `onReaderConnected`
    * získání stavu baterie pomocí `getBatteryLvl` metody
    * získání stavu karty pomocí `isCardInserted` metody
    * odpojení od čtečky pomocí `disconnect` metody
  * reakce na notifikaci `ReaderDisconnected`
    * nastavení instance na null, návrat do `ReaderConnectionManager`
  * reakce na notifikaci `onCardInserted`
    * získání instance `CardConnection` rozhraní pro komunikaci s kartou pomocí `getCardProvider` metody, inicializace podpisového SDK
  * reakce na notifikaci `onCardRemoved`
    * nastavení instance `CardConnection` a podpisového SDK na `null`, po znovu vložení karty je potřeba vytvořit znovu nebo může dojít k nedefinovanému chování SDK
