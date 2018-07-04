## Introduction
Here, on Moip, the customer is a service user or a buyer of your business.

## Features
### Create customer

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> taxDocument = new HashMap<>();
taxDocument.put("type", "CPF");
taxDocument.put("number", "10013390023");

Map<String, Object> phone = new HashMap<>();
phone.put("countryCode", "55");
phone.put("areaCode", "11");
phone.put("number", "22226842");

Map<String, Object> shippingAddress = new HashMap<>();
shippingAddress.put("city", "Sao Paulo");
shippingAddress.put("district", "Itaim BiBi");
shippingAddress.put("street", "Av. Brigadeiro Faria Lima");
shippingAddress.put("streetNumber", "3064");
shippingAddress.put("state", "SP");
shippingAddress.put("country", "BRA");
shippingAddress.put("zipCode", "01451001");

Map<String, Object> customer = new HashMap<>();
customer.put("ownId", "customer_own_id");
customer.put("fullname", "Customer Full Name");
customer.put("email", "customer@mail.com");
customer.put("birthDate", "1980-5-10");
customer.put("taxDocument", taxDocument);
customer.put("phone", phone);
customer.put("shippingAddress", shippingAddress);

Map<String, Object> newCustomer = customer.create(customer, setup);
```