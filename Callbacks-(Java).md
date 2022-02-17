É recomendável que a SDK seja utilizada em **Kotlin**.

No entanto, é possível utilizar a SDK em **Java**, conforme exemplos a seguir.

##  Authenticate

```java
Merci.INSTANCE.authenticate("cpf", new MCICallback() {
    @Override
    public void onSuccess() {
    }
    @Override
    public void onError(@NotNull Throwable e) {
    }
});
```

## Revoke authentication (logout)

```java
// With lambda
Merci.INSTANCE.revokeAuthentication(() -> {
    Log.d("MCI-DEBUG", "Revoke callback with lamba");
    return null;
});

// Without lambda
Merci.INSTANCE.revokeAuthentication(new Function0<Unit>() {
    @Override
    public Unit invoke() {
        Log.d("MCI-DEBUG", "Revoke callback without lambda");
        return null;
    }
});
```

## Launch module (ex.: Market Pay)
```java
// Without lambda
Merci.INSTANCE.launch(activity, MarketPay.INSTANCE, new Function1<Throwable, Unit>() {
    @Override
    public Unit invoke(Throwable throwable) {
        Log.e("MCI-DEBUG", "Merci launch error with lambda", throwable);
        return null;
    }
});

// With lambda
Merci.INSTANCE.launch(activity, MarketPay.INSTANCE, throwable -> {
    Log.e("MCI-DEBUG", "Merci launch error without lambda", throwable);
    return null;
});
```