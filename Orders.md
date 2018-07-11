## Introduction
The **order** is the shop cart representation.

## Dependencies
`TO DO`

## Features
<details>
    <summary>Index</summary>

* [Create order](#create-order)
* [Get order](#get-order)
* [List orders](#list-orders)
* [List order' payments](#list-order-payments)
</details>

### Create order

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> subtotals = new HashMap<>();
subtotals.put("shipping", 15000);

Map<String, Object> amount = new HashMap<>();
amount.put("currency", "BRL");
amount.put("subtotals", subtotals);

Map<String, Object> product1 = new HashMap<>();
product1.put("product", "Product 1 Description");
product1.put("category", "TOYS_AND_GAMES");
product1.put("quantity", 2);
product1.put("detail", "Anakin's Light Saber");
product1.put("price", 100000000);

Map<String, Object> product2 = new HashMap<>();
product2.put("product", "Product 2 Description");
product2.put("category", "SCIENCE_AND_LABORATORY");
product2.put("quantity", 5);
product2.put("detail", "Pym particles");
product2.put("price", 2450000000);

List items = new ArrayList();
items.add(product1);
items.add(product2);

Map<String, Object> customer = new HashMap<>();
customer.put("id", "CUS-XXOBPZ80QLYP");

Map<String, Object> order = new HashMap<>();
order.put("ownId", "order_own_id");
order.put("amount", amount);
order.put("items", items);
order.put("customer", customer);

Map<String, Object> responseCreation = Moip.API.orders().create(order, setup);
```

***

### Get order

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> responseGet = Moip.API.orders().get("order_id", setup);
```

***

### List orders

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> responseList = Moip.API.orders().list(setup);
```

***

### List order' payments

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> responseListOrderPayments = Moip.API.orders().listOrderPayments("order_id", setup);
```