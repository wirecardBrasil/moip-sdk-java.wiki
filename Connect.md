## Introduction
`TO DO`

## Dependencies
```java
import static br.com.moip.helpers.PayloadFactory.payloadFactory;
import static br.com.moip.helpers.PayloadFactory.value;
```

## Features

<details>
    <summary>Index</summary>

* [Ask for OAuth authorization](#ask-for-oauth-authorization)
* [Generate Access Token](#generate-access-token)
* [Refresh Access Token](#refresh-access-token)
</details>

***

### Ask for OAuth authorization

```java
String[] scopes = {"TRANSFER_FUNDS", "RECEIVE_FUNDS"};

String url = Moip.API.connect().buildUrl("APP-DVLJHW59IKOS", "http://www.exemplo.com.br/retorno", scopes, setup);

System.out.println(url);
```

***

### Generate Access Token

```java
Map<String, Object> response = Moip.API.connect().generateAccessToken("", setup);
```

***

### Refresh Access Token

```java
Map<String, Object> response = Moip.API.connect().refreshAccessToken("", setup);
```
