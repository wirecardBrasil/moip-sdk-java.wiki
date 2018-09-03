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
Map<String, Object> entry = Moip.API.entries().get("entry_id", setup);
```

***

### List entries

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> entries = Moip.API.entries().list(setup);
```
