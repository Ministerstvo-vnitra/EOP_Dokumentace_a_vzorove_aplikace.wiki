Podpisové SDK pro Android vrací chybové stavy v rámci callbacku v dvou různých metodách, a to 
* `void onFail(@NonNull StatusWord statusWord);`
* `void onInternalError(@NonNull InternalError error);`

Podpisové SDK pro iOS vrací chybové stavy v rámci `GeneralDelegate` v třech různých metodách, a to
* `func onFailed(statusWord: StatusWord)`
* `func onFailed(stringConvertible: CustomStringConvertible)`
* `func onFailed(error: Errors)`

## Chybový Status Word
Prvním typem chyb jsou chybové Status Word. Jedná se o 2-bajtovou odpověď na každou operaci prováděnou na kartě. Dojde-li k nějaké chybě, například při načítání appletu karty či pokusu o autentizaci uživatele, karta hlásí chybu pomocí tohoto prvku. Chyba je v SDK zpracována a není-li možné pokračovat, je předložena uživateli v podobě výčtového typu s popisky chyb definovaném ve třídě `StatusWord`. Na chybu v podobě Status Word lze často reagovat opakováním operace, nejedná-li se již o konečný stav, například v případě zablokovaného PINového objektu.

## Interní chyby SDK
Tato skupina chyb zahrnuje všechny zbývající chyby v SDK nespadající do odpovědi karty Status Word. Mezi nejčastější chyby tohoto typu patří chyba komunikace se čtečkou, špatný formát odpovědi, zablokovaný applet či neplatný kontejner. Hodnoty jsou definovány ve výčtovém typu `InternalErrors` (iOS: `Errors`).
