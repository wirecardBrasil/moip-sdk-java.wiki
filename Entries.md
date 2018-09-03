## Introduction
`TO DO`

## Dependencies
`TO DO`

## Features
<details>
    <summary>Index</summary>

* [Get entry](#get-entry)
* [List entries](#list-entries)
</details>

### Get entry

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> newCustomer = Moip.API.entries().get("entry_id", setup);
```

***

### List entries

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> newCustomer = Moip.API.entries().list(setup);
```
