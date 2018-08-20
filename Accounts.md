## Introduction
`TO DO`

## Dependencies
`TO DO`

## Features

<details>
    <summary>Index</summary>

* [Check account existence](#check-account-existence)
* [](#)
* [](#)
* [](#)
</details>

### Check account existence
| authorization | able |
| :---: | :---: |
| Basic Auth | ❌ |
| OAuth | ✅ |

```java
Map<String, Object> hasAccount = Moip.API.accounts().checkExistence(_"ARGUMENT"_, setup);
```
> The search argument can be a tax document number (with punctuation) or an e-mail.

| response | account |
| :---: | :---: |
| 200 | exist |
| 400 | invalid |
| 404 | does not exist |