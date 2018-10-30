1. Vývojář používající podpisové SDK volá `initializeSession` (iOS: `initialize`), je provedena selekce appletu a ověření karty.
2. Vývojář volá `getContainerList` (iOS: `getContainers`) a je mu vrácen seznam kontejnerů na kartě.
3. Volitelné – vývojář volá `getCertificate`, `getPublicKey` pro získání informací o klíči kontejneru.
4. Volitelné – vývojář volá `verify` pro ustanovení sessionPINu/verifikace.
5. Vývojář volá `signData` pro vykonání digitálního podpisu, v případě potřeby je mu vrácen požadavek na zadání PINu, jinak je mu předán výsledek operace.
6. Vývojář volá `finalizeSession` (iOS: `reset`) pro ukončení práce s podpisovým SDK.
