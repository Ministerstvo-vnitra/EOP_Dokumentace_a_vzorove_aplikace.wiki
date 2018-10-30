## Přehled komponent

Řešení pro práci s podpisovým SDK se skládá z následujících částí:
* Modulu Wrapper, definující rozhraní (Android interface/iOS protocol) pro práci s BLE čtečkami a kartou, a zároveň i jejich stavové hodnoty propagované skrze callback volání (Android listener/iOS delegate). Tento modul neobsahuje konkrétní implementaci, pouze definuje rozhraní pro ostatní moduly.
* Modulů čteček Acs, Feitian a Gemalto implementující rozhraní pro práci s BLE čtečkami a komunikaci s kartou. Tyto moduly jsou závislé na modulu Wrapper.
* Modulu ApduSender poskytující zasílání APDU příkazů na kartu a to v klasickém/secure režimu. Tento modul je závislý na modulu Wrapper.
* ApduSDK modulu poskytující API pro práci s eOP podpisovým appletem. Tento modul je závislý na modulu Wrapper a ApduSender.

Součástí dodávky je i ukázkový projekt, v kterém je znázorněno použití podpisového SDK, společně s připojením ke čtečce.

## Obsah dokumentace
1. [Přehled komponent](Přehled-komponent)
2. [Wrapper](Wrapper)
    1. [Wrapper iOS](Wrapper---iOS)
    2. [Wrapper Android](Wrapper-Android)
3. [Čtečky](Čtečky)
    1. [Čtečky iOS](Čtečky-iOS)
    2. [Čtečky Android](Čtečky-Android)
4. [Podpisové SDK](Podpisové-SDK)
    1. [Integrace SDK](Integrace-podpisového-SDK)
    2. [Popis rozhraní podpisového SDK](Popis-rozhraní-podpisového-SDK)
    3. [Podpisová schémata](Podpisová-schémata)
    4. [Pinové objekty](Pinové-objekty)
    5. [Kontejnery](Kontejnery)
    6. [Flow použití podpisového SDK](Flow-použití-podpisového-SDK)
    7. [Chybové stavy](Chybové-stavy)
    8. [Ukázka použití asynchronního API](Ukázka-použití-asynchronního-API)