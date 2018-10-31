Rozhraní podpisového SDK je plně asynchronní, tudíž všechna volání jsou neblokující a mohou být volána z hlavního vlákna aplikace (Android). Pro použití rozhraní je nutné mít SDK inicializované implementací `ICardConnection` (iOS: `ProvidingCardConnection`) rozhraní, která poskytuje spojení s kartou.
Kvůli asynchronní povaze rozhraní jsou všechny výsledky volání vráceny v callback (iOS: delegate) voláních. Spolu s popisem rozhraní jsou uvedeny i nejčastější chyby týkající se konkrétních metod.

## `initializeSession` (iOS: `initialize`)
Statická metoda sloužící k inicializaci SDK. Lze zavolat až poté, co bylo ustanoveno spojení se čtečkou. Metoda vybere podpisový applet karty, ověří její podpis pomocí veřejného klíče a zkontroluje stav karty. Tato metoda by měla být volána při každém odpojení a připojení karty, jinak nelze zaručit správnou funkčnost SDK. 
Časté chyby:
* `SW 6A86h` – selekce appletu dle AID neproběhla úspěšně, nejedná se o EOP kartu s podpisovým appletem.
* `InternalErrors.APPLET_NOT_ACTIVATED` – applet není aktivován.
* `InternalErrors.APPLET_BLOCKED` – podpisový applet byl deaktivován, opětovná aktivace není možná (nutné vydání nové karty).

## `getContainerList` (iOS: `getContainers`)
Tato metoda získá informace o kontejnerech z karetních souborů `keyinfo`, `keymapinfo` a `cmapfile`. Soubory jsou načteny a informace o jednotlivých kontejnerech uloženy do modelu `ContainerBasic` (iOS: `Container`), který seskupuje data všech souborů. Výsledkem operace je list kontejnerů na kartě.

## `getCardId`
Tato metoda získá ID karty. Jedná se o pole bytů o velikosti 16.

## `finalizeSession` (iOS: `reset`)
Metoda sloužící k resetování stavu karty (ukončení session). Reset je implementován dvěma způsoby. První, tzv. “hard” reset, hardwarově odpojí a připojí kartu, čímž dojde ke zrušení stavu čtečky. Druhý způsob, tzv. “soft” reset, znovu vybere podpisový applet (reselect), čímž jsou zrušeny stavové informace karty. Po úspěšném ukončení této metody je zneplatněn session PIN, klíče pro secure messaging (zabezpečený kanál) a uživatel je odhlášen. 

## `getCertificate`
Metoda sloužící k získání certifikátu kontejneru. V průběhu metody je získán souborový systém karty, v němž je nalezen pomocí indexu kontejneru identifikátor souboru s certifikátem. Soubor je načten, rozbalen ze zip archivu a předán výslednému callbacku. Certifikát je pouze volitelná část kontejneru, tudíž mohou existovat kontejnery, které nemají certifikát.
Časté chyby:
* `InternalErrors.INVALID_CONTAINER` – po volání InitializeSession nedošlo k volání getContainerList, client nemusí mít aktuální seznam kontejnerů.

## `verify`
Tato metoda slouží k verifikaci nebo k vygenerování session PINu. Pomocí metody `getPinInfo()` je potřeba zjistit, zda lze k danému PINovému objektu vytvořit seession PIN. V případě obyčejné verifikace je parametr `generateSessionPin` nastaven na `false`. V případě generování sessionPinu je ve výsledném callbacku v případě úspěchu obsažen i vygenerovaný session PIN.
Časté chyby:
* `SW 63CXh` – PINový objekt neverifikován, zbývá X pokusů

## `verifyUsingSessionPin`
Tato metoda slouží k verifikaci pomocí session PINu. Společně se session PINem je potřeba specifikovat, ke kterému PINovému objektu je session PIN vázán.

## `unverify`
Jedná se o inverzní operaci k metodě verify. Metoda odhlásí uživatele u specifického PINového objektu.

## `isVerified`
Metoda sloužící ke zjištění, zda-li je uživatel autentizován specifikovaným PINovým objektem.

## `getPinInfo`
Metoda sloužící ke zjištění podrobných informací o PINovém objektu. Více informací v [Pinové objekty](Pinové-objekty).

## `signData`
Tato metoda podepíše data reprezentovaná jako pole bytů privátním klíčem patřícím k danému kontejneru. Během metody musí být ustavena vzájemná autentizace a příkazy jsou následně posílány pomocí Secure Messanging. Před podpisem se musí uživatel autentizovat. Metoda zjistí, zda-li je uživatel již přihlášen potřebným PIN objektem a v případě úspěchu pokračuje v podpisu. V opačném případě je uživatel vyzván k přihlášení potřebným PINovým objektem. Po úspěšné verifikaci je možné díky callbacku pokračovat v podpisové operaci. Není-li uživatel přihlášen, a přesto je skrze callback vyžadováno pokračování operace, metoda končí s chybovým status word. K podpisu je použit jeden z algoritmů definovaných v [Podpisová schémata](Podpisová-schémata). Algoritmus musí být předem specifikován.
