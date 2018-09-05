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
Map<String, Object> url = Moip.API.connect().buildUrl("client_id", "redirect_uri", "RECEIVE_FUNDS, MANAGE_ACCOUNT_INFO, TRANSFER_FUNDS", setup);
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
