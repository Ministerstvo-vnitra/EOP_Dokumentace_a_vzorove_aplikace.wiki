Pro ukázku použití SDK jsou 

```
// implementace CardConnection získána z API čtečky po úspěšném připojení k čtečce
CardConnection implementation = reader.getCardProvider();

ApduProvider.initializeSession(implementation, new InitializeCallback() {
    @Override
    public void onSuccess(@NonNull ApduProvider provider) {
        // výsledek úspěšné asynchronní operace
        // získána instance ApduProvider nad kterou lze volat metody API
    }

    @Override
    public void onFail(@NonNull StatusWord statusWord) {
        // metoda selhala s chybovým status word
        // popis chyby je specifikován v enumu StatusWord
    }

    @Override
    public void onInternalError(@NonNull InternalErrors error) {
        // metoda selhala s chybou uvnitř SDK
        // popis chyby je specifikován v InternalErrors
    }
});
```

```
public class ApduModel implements ContainerListCallback,SignatureCallback {

    public void getContainerList(@NonNull ApduProvider provider) {
        provider.getContainerList(this);
    }

    public void signData(@NonNull ApduProvider provider,
                         @NonNull ContainerBasic container) {

        // data k podpisu
        byte[] dataToSign = "Hello".getBytes();

        // pro kontejnery s klíčem založeným na eliptických křivkých je
        // potřeba zvolit vyhovující schéma (ECDSA).
        AlgorithmID alg = container.getKeyType().isElliptic() ? 
                ECDSA_SHA512 : RSA_SHA512_PKCS1_PADDING;

        provider.signData(container, dataToSign, alg, this);
    }


    @Override
    public void onSuccess(@NonNull List<ContainerBasic> containers) {
        // výsledek úspěšné asynchronní operace 
        // výsledkem je list kontejnerů na kartě
    }

    @Override
    public void onSuccess(@NonNull byte[] data) {
        // výsledek úspěšné asynchronní operace společně s polem bytů 
        // tvořící elektronický podpis.
    }

    @Override
    public void onVerificationNeeded(@NonNull VerifyCodes pinReference,
                                     SignatureContinueCallback callback) {
        // je vyžadována autentizace PINovým objektem pinReference, 
        // po úspěšné verifikaci je možné pokračovat v podpisu metodou
        // callback.onVerificationDone();
    }

    @Override
    public void onFail(@NonNull StatusWord statusWord) {
        // metoda selhala s chybovým status word
        // popis chyby je specifikován v enumu StatusWord
    }

    @Override
    public void onInternalError(@NonNull InternalErrors error) {
        // metoda selhala s chybou uvnitř SDK
        // popis chyby je specifikován v InternalErrors
    }
}
```