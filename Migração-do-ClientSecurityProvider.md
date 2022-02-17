# Migração do ClientSecurityProvider

A partir da v1.9.3 a interface `ClientSecurityProvider` foi atualizada e passou a contar com duas funções
* `externalToken`: nesta função deve ser informado o token de sessão gerenciado pelo aplicativo
* `retryToken`: esta função será executada caso o token de sessão informado em `externalToken` for inválido. Nesta função o aplicativo tem a oportunidade de gerar e retornar um novo token de sessão que seja válido

## Exemplo

```java
import org.jetbrains.annotations.NotNull;
import foundation.merci.external.data.model.MCICallback;
import kit.merci.provider.ClientSecurityProvider;

class SampleSecurityProvider implements ClientSecurityProvider {
    @Override
    public void externalToken(@NotNull MCICallback<String> callback) {
        callback.onSuccess("0123456789");
    }

    @Override
    public void retryToken(@NotNull String status, @NotNull MCICallback<String> callback) {
        callback.onSuccess("0123456789");
    }
}
```

### Tabela de status

| Status | Descrição |
| ------ | --------- |
| `412`  | Token inválido na API de validação |

### Observações

A classe MCICallback sofreu alterações para, em caso de sucesso, retornar um valor.

Antes:
```kotlin
import kit.merci.MCICallback

interface MCICallback {
    fun onSuccess()
    fun onError(e: Throwable)
}
```

Agora:
```kotlin
foundation.merci.external.data.model.MCICallback

interface MCICallback<T : Any> {
    fun onSuccess(result: T?)
    fun onError(e: Throwable)
}
```



