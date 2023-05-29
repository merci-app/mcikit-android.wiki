# Configurações Merci-Kit Android

## Pré-Requisitos
````groovy
- Android Version: 5.0 ou superior
- Kotlin: 1.5 ou superior
- Androidx
- Compatibilidade com Java 8
````

## Credenciais:
A Dock fornece as credenciais `Client-Id` e `Client-Secret`, que são necessárias para instanciar a SDK.
Para gerar as credenciais, é necessário que envie para o time de setup o **appId** (package name/id) e o **SHA-1**.


Para baixar as dependências da SDK, são necessárias as credenciais abaixo, que são fornecidas pela Dock:
- Git-User
- Git-Token

## Dependências:

Para configurar Merci-Kit em seu projeto primeiro adicione no root do seu `build.gradle` o 
repositório que irá permitir o download do mci-kit:
```groovy

repositories {
    // Repositório do mci-kit no GitHub Packages
    maven {
        name = "customer-android"
        url = uri("https://maven.pkg.github.com/merci-app/customer-android")

        /*
            É recomendável que as credenciais sejam armazenadas em variáveis de ambiente
            ou no local.properties
         */
        credentials {
            username = git_user  // Veja o tópico **Credenciais** acima
            password = git_token // Veja o tópico **Credenciais** acima
        }
    }
}

```

Em seguida adicione adicione a dependência mci-kit no gradle do seu aplicativo:
```groovy
dependencies {
    implementation 'kit.merci.sdk:mci-kit:1.9.11'
    implementation 'kit.merci.sdk:mci-market-place:1.9.11'
    implementation 'kit.merci.sdk:mci-pay:1.9.11'
    implementation 'kit.merci.sdk:mci-withdraw:1.9.11'
}
```
Observações: 
* A partir da versão 1.9.6 o _**compileSdkVersion**_ é 31 (Android 12)
* Até a versão 1.8.1 os artefatos seguiam a nomenclatura 'kit.merci:mci-*'
* É necessário sempre ter a dependência do mci-kit para que funcione corretamente a base
do SDK

## Whitelist
Para a utilização do SDK é necessário o envio de algumas informações do aplicativo cliente para que o 
mesmo entre na nossa lista de Whitelist. Para isso é necessário enviar as seguintes informações:

- AppId: O mesmo usado para a PlayStore do. Ex.: `com.android.app.cliente`
- SHA-1 Keystore: Esse hash deve ser extraído do arquivo de certificado que assina a APK, seja a keystore de debug/desenvolvimento, seja a keystore de release. Para mais detalhes, acesse [este guia](https://developers.google.com/android/guides/client-auth)

Notar que aplicativos distribuídos pela Play Store no formato bundle e pelo Firebase (App Distribution) utilizam certificados próprios, sendo necessário informar o SHA-1 destes certificados para o time Dock.

Abaixo o caminho para obter os respectivos SHA-1:
* App distribuído na Play Store no formato bundle: Play Console > Selecionar o app > App Integrity > App Signing
* App distribuído no Firebase (App Distribution): Firebase Console > Selecionar o app > App Distribution > Releases > View certificate

Observações: 
- Enviar o SHA-1 sem os separadores ":" Ex.: `ABCDEFGH4E11A09403BDED58E06B141219B0057E`
- Para acessar a SDK em modo debug, é necessário informar também o SHA-1 da keystore de debug 

## API
Deverá ser fornecido uma API REST que possua uma rota autenticada para que seja possível realizar a validação do _token_ fornecido pelo aplicativo.
Nessa API iremos enviar o _token_ e o _vat-number_, a API deverá responder com um código de retorno **2XX** quando válido e **4XX** para informações invalidas.

### Exemplo

```
REST URL: https://BASE_URL/VALIDATION_PATH
METHODS: [POST|PUT|DELETE]
REQUEST: {
    vatNumber: "",
    token: ""
}
RESPONSE:
RESPONSE CODE: [2XX|4XX]
```

## Inicialização

Observação: os exemplos a seguir ilustram a utilização da SDK utilizando **Kotlin**.
Caso for necessário executar a SDK em **Java**, veja [Guia de utilização em Java](https://github.com/merci-app/mcikit-android/wiki/Guia-de-Utiliza%C3%A7%C3%A3o-em-Java).

A framework deverá ser iniciada no método `onCreate` do seu `Application` :

```kotlin
Merci.instantiate(
                application = this,
                clientId = "<seu-client-id>",
                clientSecret = "<seu-client-secret>",
                environment = Environment.SANDBOX ou Environment.PRODUCTION,
                clientSecurityProvider = SuaClasseClientSecurityProvider(),
                clientProvider = SuaClasseClientProvider() 
                )
```

O parâmetro clientProvider pode ser uma classe sua que herda de `ClienteProvider`, útil para que
sua app seja notificada sempre que o `mci-kit` necessite solicitar algo, por exemplo:
````kotlin
class SuaClasseClientProvider : ClientProvider() {

    /**
        Sempre que for identificado que o usuáio não esta autenticado iremos
        notificar o seu app a partir dessa função.
     **/
    override fun authenticate() {
    }

    /**
        Sempre que o usuário clicar nas ações de Solicitar Suporte dentro do mci-kit iremos  * notificar seu app a partir dessa função
     **/
    override fun supportRequested(context: Context) {
    }

    /**
        Eventos de Analytics trackeados dentro do SDK serão notificados nessa função de callback
     **/
    override fun onEvent(name: String, params: Map<String, Any>) {
    }

    /*
        Executado quando usuário clicar no botão de ajuda na função saque
     */
    override fun onWithdrawSupportRequested(activity: FragmentActivity) {
    }

    /*
        Opcional. Executado quando houver falha de API por motivo de credenciais inválidas.
     */
    override fun onUnauthorized(url: String?) { }

    /*
        Opcional. Executado quando usuário tentar executar uma transação (compra, saque, etc) e 
        não houver conta elegível para completar a operação.
     */
    override fun onNoCustomerAccount(activity: FragmentActivity) { }
    
}
````
O parâmetro clientSecurityProvider pode ser uma classe sua que herda de `ClientSecurityProvider`, 
utilizada para que o aplicativo cliente envie o Token de Sessão para validações de segurança:

````kotlin
 class SuaClasseClientSecurityProvider : ClientSecurityProvider {
                             
     /**
        Nessa função deverá ser retornado o token de sessão
     **/     
     override fun getSessionToken(): String {
       return "<TOKEN_SESSION>"
     }
}
````

**Observação:** a partir da versão 1.9.3, o `ClientSecurityProvider` foi reformulado. Clique [aqui](https://github.com/merci-app/mcikit-android/wiki/Migra%C3%A7%C3%A3o-do-ClientSecurityProvider) para mais informações.

## Autenticação

Para utilizar os recursos da framework é necessário autenticar o usuário como exibido a seguir:
````kotlin
Merci.authenticate(vatNumber = "<cpf-do-usuario>", object: MCICallback {
                override fun onSuccess() {
                }

                override fun onError(e: Throwable) {
                }
            })
````

Para realizar o logout:
````kotlin
Merci.revokeAuthentication()
````

Para checar se o usuário esta autenticado na nossa plataforma:
````kotlin
Merci.isAuthenticated()
````

O proceso de autenticação deve ocorrer uma única vez.
Sugerimos efetuar a autenticação da SDK Merci logo após efetuarem o processo de login do seu aplicativo.
Sempre que o usuário efetuar logout em seu aplicativo, é obrigatório chamar o método Revoke em nossa SDK.

## Iniciar Markey Pay

Para iniciar Market Pay é necessário chamar o método de launch da seguinte forma:
````kotlin
Merci.launch(this, MarketPay)
````

## Iniciar uma venda

Para iniciar uma venda direta, é necessário chamar o método abaixo, informando o identifcador do estabelecimento como mostra a seguir:
````kotlin
try {
    Merci.launch(this, Merchant("<merchant-id>"))
} catch (e: MerchantNotFound) {
    // Será enviado uma Exception caso o Merchant não seja encontrato em nossa plataforma
}
````

## Iniciar Pagar

Para iniciar o módulo de pagar, é necessário chamar o método de launch da seguinte forma:
````kotlin
Merci.launch(this, Payment)
````

## Iniciar Sacar:
Para iniciar o módulo de Sacar, é necessário chamar o método de launch da seguinte forma:

````kotlin
Merci.launch(this, Withdraw(enableSupport = 'true OU false'))
````

Caso enableSupport for true, será exibido um ícone de help (?) e quando o usuário clicar será executado
o seguinte callback dentro da classe ClientProvider:

````kotlin
override fun onWithdrawSupportRequested(activity: FragmentActivity) {

}
````

## Alterar identidade visual default

O mci-kit permite que o cliente altere a identidade visual dos principais pontos do framework. 
Para isso é necessário definir os seguintes parâmetros:
````xml

<!-- 
   Cor de fundo da tela inicial do market place. 
   Se não informado, será usada a cor azul escuro.
-->
<item name="homeBackgroundColor" type="color"></item>

<!-- 
   Cor de texto dos botões de categoria do market place.
   Se não informado, será usada a cor branca.
-->
<item name="homeTitleColor" type="color"></item>

<!-- 
   Cor dos botões de ação.
   Se não informado, será usado a cor coral.
-->
<item name="actionTintColor" type="color"></item>

<!-- 
   Cor do texto dos botões de ação.
   Se não informado, será usada a cor branca.
-->
<item name="actionTextTintColor" type="color"></item>

<!-- 
   Cor dos botões da toolbar.
   Se não informado, será usada a cor coral.
-->
<item name="actionBarTintColor" type="color"></item>

<!-- 
  Cor da progress bar (loading). 
  Se não informada, será usada a cor coral.
-->
<item name="loadingTintColor" type="color"></item>

<!-- 
  Imagem exibida na toolbar do market place. 
  Se não informado, será exibido um logo da Merci.
-->
<item name="homeImage" type="drawable"></item>

<!-- 
  Imagem exibida ao quando uma transação é concluída com sucesso. 
  Se não informado, será exibido um logo da Merci.
-->
<item name="brandImage" type="drawable"></item>

<!-- 
  Identificação do cliente/emissor na UI.
  Se não informado, será usado "MCIKit".
-->
<item name="clientName" type="string"></item>

<!-- 
   Imagem exibida na home da feature Pagar.
   Se não informado, será usada a imagem: shorturl.at/cfpAO
-->
<item name="mciPayImage" type="drawable"></item>

<!-- 
   Imagem exibida na home da feature Sacar.
   Se não informado, será usada a imagem: shorturl.at/cfpAO
-->
<item name="mciWithdrawImage" type="drawable"></item>
````
## Analytics
Eventos trackeados dentro do SDK que serão notificados na função `onEvent` no `ClientProvider`. Os objetos expostos nas notificações serão todos no padrão JSON, permitindo a fácil leitura por qualquer plataforma.

```
------------------------------------------------------------------------

MerciSDK_UserAuthenticationNotification:
{
    "timestamp": "1573728019",
    "status": "authenticaded|revoked"
}
------------------------------------------------------------------------

MerciSDK_ModulePresentationNotification:
{
    "timestamp": "1573728019",
    "module": "marketplace|payment|wallet",
    "status": "presented|dismissed"
}
------------------------------------------------------------------------
    
MerciSDK_MerchantPresentationNotification:
{
    "timestamp": "1573728019",
    "merchant": {
        "id": "66a42b85-6c02-455b-a3e2-f4ebea478e63",
        "name": "Uber Pré-Pago"
    },
    "status": "presented|dismissed"
}
------------------------------------------------------------------------

MerciSDK_TransactionNotification:   
{
    "timestamp": "1573728019",
    "merchant": {
        "id": "66a42b85-6c02-455b-a3e2-f4ebea478e63",
        "name": "Uber Pré-Pago"
    },
    "amount": 123.45,
    "status": "started|canceled|failed|completed"
}   

[Merci @ 2022](https://merci.com.br)
