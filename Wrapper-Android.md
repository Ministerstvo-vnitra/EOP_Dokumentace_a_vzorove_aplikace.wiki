Modul wrapper je v rámci Android distribuován jako aar knihovna, která je dostupná jak v git projektu tak i v jcenter repozitáři. Modul lze do aplikace přidat vložením do dependencies bloku v `build.gradle` souboru:

V rámci integrace připojení k čtečkám do aplikace je potřeba použít následující rozhraní:
* `Pairing` rozhraní definující proces párování se čtečkou.
* `ReaderConnectionManager` rozhraní definující vyhledávání spárovaných čteček a připojení ke konkrétní čtečce.
* `CardReader` rozhraní definující funkcionalitu připojené čtečky.
* `CardConnection` rozhraní definující komunikaci s vloženou kartou.

Zároveň je v rámci modulu Wrapper definován objekt `Reader` popisující čtečku a její charakteristiky (název, MAC adresa, přezdívka).

## Pairing
Rozhraní definující párování s čtečkou. Rozhraní definuje následující metody:
* `startSearching(@NonNull OnSearchListener listener)` - metoda sloužící k nalezení doposud nespárovaných čteček. Výsledky metody jsou propagovány skrze `OnSearchListener` obsahující callback metody `onEnableBluetoothAdapter()`, která je navrácena není-li zapnuté bluetooth a `onReaderFound(Reader device)` vracející nalezené nespárované čtečky v okolí.
* `stopSearching()` - metoda zruší probíhající vyhledávání nespárovaných čteček.
* `pairWithReader(@NonNull Reader reader, @NonNull OnPairWithReaderListener pairingListener)` - metoda sloužící ke spárování čtečky nalezlé pomocí metody `startSearching()`, výsledek metody je propagován skrze `OnPairWithReaderListener` obsahující callback metody pro úspěch `onReaderPaired(Reader reader)` a chybu `onError(@NonNull Exception e)`.
* `unpairReader(@NonNull Reader reader)` - metoda sloužící k odpárování spárované čtečky. Pro další použití této čtečky je potřeba ji znovu spárovat.
* `getPairedDevices()` - metoda sloužící k získání seznamu spárovaných zařízení.
* `changeDeviceName(@NonNull Reader reader, @NonNull String newName)` - metoda sloužící k nastavení přezdívky (nickname) čtečky.
* `finalizePairing()` - metoda sloužící k uvolnění zdrojů potřebných pro párovací proces.

Inicializace je závislá od konkrétní čtečky, popsáno v kapitole [Čtečky](Čtečky-Android).