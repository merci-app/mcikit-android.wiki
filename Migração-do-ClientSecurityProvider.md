# Migração do ClientSecurityProvider

A partir da v1.9.3 a interface `ClientSecurityProvider` foi atualizada e passou a contar com duas funções
* `externalToken`: nesta função deve ser informado o token de sessão gerenciado pelo aplicativo
* `retryToken`: esta função será executada caso o token de sessão informado em `externalToken` for inválido. Nesta função o aplicativo tem a oportunidade de gerar e retornar um novo token de sessão que seja válido

## Exemplo

```kotlin
import foundation.merci.external.data.model.MCICallback
import kit.merci.provider.ClientSecurityProvider

class SampleSecurityProvider : ClientSecurityProvider {

    override fun externalToken(callback: MCICallback<String>) {
        val currentSessionToken = ... // Retrieve current session token
        callback.onSuccess(currentSessionToken)
    }

    override fun retryToken(status: String, callback: MCICallback<String>) {
        val newSessionToken = ... // Generate a new session token
        callback.onSuccess(newSessionToken)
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



