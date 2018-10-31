Podpisový applet na kartě eOP definuje tři typy PINových objektů. První dva slouží k elektronickému podpisu dat – PIN a QPIN. Podpisové kontejnery umožňující vytvořit kvalifikovaný elektronický podpis jsou vázané na QPIN, jehož platnost je pouze na jednu operaci.  Naopak kontejnery umožňující pouze vytváření zaručených elektronických podpisů jsou vázány na PIN, jehož platnost je v rámci celé session (pokud není odhlášen). Posledním PINovým objektem je PUK, který slouží k odblokování PIN a QPIN objektu. PINové objekty jsou definovány v výčtovém typu `VerifyCodes` a obsahují:
* PIN
* PUK
* QPIN

Informace o PINovém objektu jsou uloženy ve třídě `PinInfoBasic` a lze je získat voláním metody API `getPinInfo(VerifyCodes pinReference)`. Jejich součástí je např. minimální a maximální podporovaná délka PINu, počet možných pokusů o verifikaci před zablokováním PINového objektu, informace o tom, zda-li je možné změnit PIN, odblokovat jej či ustanovit nad ním session PIN.