# Integrace
Implementace protokolů ze sekce [Wrapper iOS](Wrapper---iOS) je poskytována pro tři druhy čteček (ACS, Feitian, Gemalto) formou tří podů. Pro každou čtečku je k dispozici Service, který implementuje `SpecificReaderConnectionServiceProtocol` (tedy i `ReaderConnectionServiceProtocol`) a také `Manufactured`. Tyto services (dále jen služba) jsou `ACSConnectionService`, `FeitianConnectionService` a `GemaltoConnectionService` přičem mají jednotné chování.

Pro integraci těchto podů do projektu postačí v cílové aplikaci inicializovat cocoapods pomocí `pod init` a následně do odpovídajícího `Podfile` vložit tyto řádky:

```
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/Ministerstvo-vnitra/EOP_iOS_podspecs.git'

target <target_využívající_všechny_čtečky> do     
    pod 'ACSReader'
    pod 'FeitianReader'
    pod 'GemaltoReader'

target <target_spustitelný_na_simulátorech> do   
    pod 'ACSReader'
    pod 'FeitianReader'

# SDK pro čtečky od firmy Gemalto neposkytuje všechny potřebné architektury pro buildy applikace na simulátory. Je tedy nezbytné tento pod z tohoto targetu vynechat.
# pod 'GemaltoReader' 
```
Použití čteček vyžaduje v integrující aplikaci změnit nastavení `Bitcode enabled` na `NO`.

## Popis a integrace `ACSReader` a `FeitianReader`
```
import UIKit
import ACSReader
import FeitianReader
import CardConnectionWrapper

class ViewController: UIViewController {

    let acsService = ACSConnectionService()
    let feitianService = FeitianConnectionService()

    override func viewDidLoad() {
        super.viewDidLoad()
        acsService.delegate = self
        feitianService.delegate = self
    }

    override func viewDidAppear() {
        super.viewDidAppear()
        acsService.scanReadersForPairing()
    }

    
    override func viewDidDisappear() {
        super.viewDidDisappear()
        // můžeme zavolat stopScanning(), v případě že se scanovalo se scanování zastaví, jinak se nestane nic.
        acsService.stopScanning()
    }
}

extension ViewController: ReaderConnectionServiceDelegate {

    func didPairWith(reader: SmartCardReaderProtocol, connected: Bool) {
        // parametr reader je k dispozici, v acsService.knownReaders se již nachází taky.
    } 

    func didUpdate(knownReaders: [SmartCardReaderProtocol]) {
        // po spárování se zavolá i tahle funkce, hodí se ji využít například pro update UI nějaké tableView/collectionView …
    }

    // jestli se do čtečky po jejím připojení / spárování vloží karta, nebo jestli je karta už v čtečce vložena, zavolá se tato metoda
    // v druhém případě je typicky volána pár vteřin po didConnect nebo didPairWith
    func didInsertCard(connection: ProvidingCardConnection, on reader: SmartCardReaderProtocol) {
        // můžeme pracovat s parametrem connection
        let result = connection.send(apdu: Data())
        // ... 
    }
}
```

## Popis integrace GemaltoReader
Hlavní důvod, proč má integrace podu `GemaltoReader` v této dokumentaci vlastní sekci, je kvůli konstruktoru třídy `GemaltoConnectionService`. Tato třída vyžaduje naproti ostatním službám i parametr `gemaltoApplicationSignature` typu `[UInt8]`. Pro správné fungování SDK od firmy Gemalto (se kterým pracuje tento pod) je totiž nezbytné mít správně 
nastaven bundle identifier aplikace (dále bundleID), ve které se pod `GemaltoReader` nachází a k tomuto bundleID mít zaobstarán jedinečný klíč. Tento klíč může firma Gemalto poskytnout zájemcům v případě podepsání OEM smlouvy. Více informací ohledně smlouvy se nachází v dodatku A.

Stručně řečeno, jestli ve vaší aplikaci chcete využít i čtečky Gemalto CT 1100, je nutné změnit její bundleID a taky parametr 1gemaltoApplicationSignature1. Nicméně pro případy testování byl od firmy Gemalto poskytnut klíč, který se váže na bundleID 1com.evaluation.idgo1 (tento klíč je v nasledujícím příkladu použit).
```
import UIKit
import GemaltoReader

class ViewController: UIViewController {

let gemaltoService = GemaltoConnectionService(gemaltoApplicationSignature: [0x0C, 0x26, 0xA6, 0xF2, 0x21, 0xEB, 0xC4, 0xE0, 0x38, 0x83, 0x86, 0x29, 0xD4, 0x84 0x67, 0xE5]
    // příklad spárování naleznete v předchozí sekci
}
```

## Integrace více čtečekových služeb pod jednou službou
Při implementaci UI v aplikaci se Vám může hodit následující třída, která všechny požadované čtečkové služby obaluje a dokáže poskytovat informace od všech služeb přes jednoho delegáta. Její využití značně ulehčuje integraci vícero služeb do jednoho `View` nebo `ViewController`.

```
import Foundation
import ReaderConnectionWrapper

/// The main connection service layer which encapsulates other connection services and their delegates
open class CombinedConnectionService: ReaderConnectionServiceProtocol {
    
    // MARK: Properties
    public weak var delegate: ReaderConnectionServiceDelegate? {
        didSet {
            resetDelegates()
        }
    }
    public internal(set) var services: [String: ReaderConnectionServiceProtocol] = [:]
    public var knownReaders: [SmartCardReaderProtocol] {
        get { return combinedKnownReaders() }
        set {}
    }
    public let manufacturers: [String]
    
    // MARK: Reader Connection Service
    public init(services: [ReaderConnectionServiceProtocol & Manufactured]) {
        var manufacturers: [String] = []
        for service in services {
            self.services[service.manufacturer] = service
            manufacturers.append(service.manufacturer)
        }
        self.manufacturers = manufacturers
    }
    
    public func connect(reader: SmartCardReaderProtocol) {
        services[reader.manufacturer]?.connect(reader: reader)
    }
    
    public func disconnect(reader: SmartCardReaderProtocol) {
        services[reader.manufacturer]?.disconnect(reader: reader)
    }
    
    public func pair(reader: SmartCardReaderProtocol) {
        services[reader.manufacturer]?.pair(reader: reader)
        
    }
    
    public func unpair(reader: SmartCardReaderProtocol, onCompletion: (() -> Void)?) {
        services[reader.manufacturer]?.unpair(reader: reader, onCompletion: onCompletion)
    }
    
    public func scanReadersForPairing(untilStopped: Bool = true) {
        services.forEach { $0.value.scanReadersForPairing(untilStopped: untilStopped) }
    }
    
    /**
     Request a pairing scanning operation only on a specific service
     - parameters:
     - manufacturer: the desired service is determined by this String
     - untilStopped: boolean value indicating if the scan should be repeated until explict stopScanning call or just once. Default value is `true`
     */
    public func scanReadersForPairing(manufacturer: String, untilStopped: Bool = true) {
        services[manufacturer]?.scanReadersForPairing(untilStopped: untilStopped)
    }
    
    public func scanReadersForConnecting(untilStopped: Bool = true) {
        services.forEach { $0.value.scanReadersForConnecting(untilStopped: untilStopped) }
    }
    
    /**
     Request a connection scanning operation only on a specific service
     - parameters:
     - manufacturer: the desired service is determined by this String
     - untilStopped: boolean value indicating if the scan should be repeated until explict stopScanning call or just once. Default value is `false`
     */
    public func scanReadersForConnecting(manufacturer: String, untilStopped: Bool = false) {
        services[manufacturer]?.scanReadersForConnecting(untilStopped: untilStopped)
    }
    
    public func stopScanning() {
        services.forEach { $0.value.stopScanning() }
    }
    
    // MARK: Private
    private func combinedKnownReaders() -> [SmartCardReaderProtocol] {
        let combinedKnownReaders = services.reduce([], { (res, arg1) -> [SmartCardReaderProtocol] in
            let ((_, service)) = arg1
            var newRes = res
            newRes.append(contentsOf: service.knownReaders)
            return newRes
        })
        // sort by last seen
        return combinedKnownReaders.sorted(by: { $0.lastSeen.compare($1.lastSeen) == .orderedDescending
        })
    }
    
    /// Sets the delegate for each service to self so it can act as a layer in between each service.
    public func resetDelegates() {
        services.forEach { $0.value.delegate = self }
    }
}

// MARK: Reader Connection Service Delegate
extension CombinedConnectionService: ReaderConnectionServiceDelegate {
    
    public func didConnect(reader: SmartCardReaderProtocol) {
        delegate?.didConnect(reader: reader)
    }
    
    public func didDisconnect(reader: SmartCardReaderProtocol) {
        delegate?.didDisconnect(reader: reader)
    }
    
    public func didUpdate(service: ReaderConnectionServiceProtocol, state: ReaderConnectionServiceState) {
        delegate?.didUpdate(service: service, state: state)
    }
    
    public func didPairWith(reader: SmartCardReaderProtocol, connected: Bool) {
        delegate?.didPairWith(reader: reader, connected: connected)
    }
    
    public func didDiscover(newReader: SmartCardReaderProtocol) {
        delegate?.didDiscover(newReader: newReader)
    }
    
    public func didDiscover(knownReader: SmartCardReaderProtocol) {
        delegate?.didDiscover(knownReader: knownReader)
    }
    
    public func didUpdate(knownReaders: [SmartCardReaderProtocol]) {
        delegate?.didUpdate(knownReaders: self.knownReaders)
    }
    
    public func didInsertCard(connection: ProvidingCardConnection, on reader: SmartCardReaderProtocol) {
        delegate?.didInsertCard(connection: connection, on: reader)
    }
    
    public func didRemoveCard(on reader: SmartCardReaderProtocol) {
        delegate?.didRemoveCard(on: reader)
    }
}
```

Tedy v implementaci `ViewController`-u, který by měl na starost zobrazování stavu čteček od více služeb, se dá `CombinedConnectionService` použít nasledovně.
```
import UIKit
import ACSReader
import FeitianReader

class ViewController: UIViewController {
    // ... 
    let connectionService = CombinedConnectionService(services: [ACSConnectionService(), FeitianConnectionService(), GemaltoConnectionService(...)]
    // ...

    override func viewDidLoad() {
        super.viewDidLoad()
        connectionService.delegate = self
    }

    override func viewDidAppear() {
        super.viewDidLoad()
        // scanování by se zaplo na všech službách (ACS, Feitian, Gemalto)
        connectionService.scanReadersForConnecting()
    }
    // ...
}

extension ViewController: ReaderConnectionServiceDelegate {

    func didDiscover(knownReader: SmartCardReaderProtocol) {
        // jakmile jedna ze služeb najde nějakou čtečku ke které se umí připojit, můžeme nad CombinedConnectionService zavolat funkci connect. Interně se zavolá connect jenom na servisu který patří nalezené čtečce, tzn. ACSConnectionService by se nepokusil připojit k Feitian čtečce. 
        connectionService.connect(reader: knownReader)
    }

    func didConnect(reader: SmartCardReaderProtocol) {
        // scanování se zastaví na všech servisech connectionService.stopScanning()
    }

    func didUpdate(knownReaders: [SmartCardReaderProtocol] {
        someTableView.reloadData()
        // knownReaders obsahuje čtečky ACSReader, FeitianReader a GemaltoReader které implementují SmartCardReaderProtocol, je tedy možné je přes atribut manufacturer rozlišit i v UI.
    }
}

```