# Android
Celé řešení mobilního podpisového SDK pro Android obsahuje následující komponenty.
* Android podpisové SDK, skládající se ze dvou AAR souborů:
  * ApduSDK – obsahuje API
  * ApduSender – poskytuje závislosti pro ApduSDK
* Android demo aplikace

Podpisové SDK lze je snadno přidat do aplikace vložením následujících řádků do dependencies bloku:
```
implementation(name: 'apdu-sender-v1.2-release', ext: 'aar')
implementation(name: 'APDU-SDK-v1.0-EOP-release', ext: 'aar')
```

Podpisové SDK zároveň vyžaduje závislost na externích knihovnách `spongycastle.core` a `spongycastle.prov`, poskytující kryptografické funkce. Kryptografické knihovny spongycastle jsou běžně dostupné v repozitářích jako maven repository a lze je snadno přidat do aplikace vložením následujících řádků do dependencies bloku:
```
implementation group: 'com.madgag.spongycastle', name: 'core', version: '1.50.0.0'
implementation group: 'com.madgag.spongycastle', name: 'prov', version: '1.50.0.0'
```

# iOS
Řešení mobilního podpisového SDK pro iOS obsahuje následující komponenty.
* iOS podpisové SDK (formou cocoapods včetně závislostí)
* iOS demo aplikace

Podpisové SDK lze snadno přidat do aplikace vložením následujících řádků na začátek souboru Podfile:
```
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/Ministerstvo-vnitra/EOP_iOS_podspecs.git'
```
a následně přidat referenci na podpisové SDK vložením následujícího řádku rovněž v Podfile `pod 'APDUSDK'`.
Pomocí terminálu stačí pak zavolat příkaz `pod update`.
