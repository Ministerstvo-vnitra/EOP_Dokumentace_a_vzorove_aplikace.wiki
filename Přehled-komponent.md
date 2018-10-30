Řešení pro práci s podpisovým SDK se skládá z následujících částí:
* Modulu Wrapper, definující rozhraní (Android interface/iOS protocol) pro práci s BLE čtečkami a kartou, a zároveň i jejich stavové hodnoty propagované skrze callback volání (Android listener/iOS delegate). Tento modul neobsahuje konkrétní implementaci, pouze definuje rozhraní pro ostatní moduly.
* Modulů čteček Acs, Feitian a Gemalto implementující rozhraní pro práci s BLE čtečkami a komunikaci s kartou. Tyto moduly jsou závislé na modulu Wrapper.
* Modulu ApduSender poskytující zasílání APDU příkazů na kartu a to v klasickém/secure režimu. Tento modul je závislý na modulu Wrapper.
* ApduSDK modulu poskytující API pro práci s eOP podpisovým appletem. Tento modul je závislý na modulu Wrapper a ApduSender.

Součástí dodávky je i ukázkový projekt, v kterém je znázorněno použití podpisového SDK, společně s připojením ke čtečce.
