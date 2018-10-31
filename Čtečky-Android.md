Implementace protokolů ze sekce [Wrapper Android](Wrapper-Android) je poskytována pro tři druhy čteček (ACS, Feitian, Gemalto) formou tří androidích aar knihoven. Knihovny jsou dostupné na projektovém git. Knihovny můžete přidat do aplikace vloženém do dependencies bloku `build.gradle` souboru následující závislosti:

```
implementation(name: 'BLE-wrapper-v1.0-release', ext: 'aar')
implementation(name: 'ACS-v1.0-release', ext: 'aar')
implementation(name: 'Feitian-v1.0-release', ext: 'aar')
```
# Integrace
Párovací API lze inicializovat pro čtečky následujícím způsobem:
```
private Pairing acsPairing;

new AcsPairing.InitAsync(new InitStateListener() {
    @Override
    public void initSuccess(@NonNull Pairing pairingInstance) {
        Logger.d(TAG, "Init successful. Starting pairing process.");
        acsPairing = pairingInstance;
    }

    @Override
    public void initFailed(@NonNull Exception exception) {
        Logger.e(TAG, "Initialization was not successful!");
        // process exception
    }
}).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR, applicationContext);
```

`ReaderConnection` API lze inicializovat pro všechny čtečky následujícím způsobem:
```
private ReaderConnectionManager acsManager;

// acsManager by neměl být inicializován v hlavním vlákně
acsManager = new AcsReaderConnectionManager(applicationContext);
```