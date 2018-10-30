Modulu Wrapper definuje rozhraní (Android interface/iOS protocol) pro práci s BLE čtečkami a kartou, a zároveň i jejich stavové hodnoty propagované skrze callback volání (Android listener/iOS delegate). Tento modul neobsahuje konkrétní implementaci, pouze definuje rozhraní pro ostatní moduly.

* [Wrapper iOS](Wrapper---iOS)
* [Wrapper Android](Wrapper-Android)

# Flow práce se čtečkami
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
