## Introduction
That is the scariest topic for the seller. 😨

But relax... It will not hurt, I promise!

We know, when its happening is very bad. But don't worry, we have a excellent risk analysis team, and we work hard to give you all security that you need to be happy and worry only about your business. 🤑🎉

## Dependencies
`TO DO`

## Features
<details>
    <summary>Index</summary>

* [Refund payment](#refund-payment)
  * [Refund to credit card](#refund-to-credit-card)
  * [Refund to bank account](#refund-to-bank-account)
  * [Refund to Moip account](#refund-to-moip-account)
* [Refund order](#refund-order)
  * [Refund to credit card](#refund-to-credit-card-1)
  * [Refund to bank account](#refund-to-bank-account-1)
  * [Refund to Moip account](#refund-to-moip-account-1)
* [Get refund](#get-refund)
* [List refunds of a payment](#list-refunds-of-a-payment)
* [List refund of a order](#list-refund-of-a-order)
</details>

### Refund payment

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

#### Refund to credit card
```java
Map<String, Object> newRefund = Moip.API.refunds().refundPayment("payment_id", setup);
```

#### Refund to bank account
```java
Map<String, Object> taxDocument = new HashMap<>();
taxDocument.put("type", "CPF");
taxDocument.put("number", "57390209674");

Map<String, Object> holder = new HashMap<>();
holder.put("fullname", "Jose Silva");
holder.put("taxDocument", taxDocument);

Map<String, Object> bankAccount = new HashMap<>();
bankAccount.put("type", "CHECKING");
bankAccount.put("bankNumber", "001");
bankAccount.put("agencyNumber", 4444444);
bankAccount.put("agencyCheckNumber", 2);
bankAccount.put("accountNumber", 1234);
bankAccount.put("accountCheckNumber", 1);
bankAccount.put("holder", holder);

Map<String, Object> refundingInstrument = new HashMap<>();
refundingInstrument.put("method", "BANK_ACCOUNT");
refundingInstrument.put("bankAccount", bankAccount);

Map<String, Object> refundBankAccount = new HashMap<>();
refundBankAccount.put("refundingInstrument", refundingInstrument);

Map<String, Object> newRefund = Moip.API.refunds().refundPayment(refundBankAccount, "payment_id", setup);
```

#### Refund to Moip account
```java
Map<String, Object> moipAccount = new HashMap<>();
moipAccount.put("id", "moip_account_id");

Map<String, Object> refundingInstrument = new HashMap<>();
refundingInstrument.put("method", "MOIP_ACCOUNT");
refundingInstrument.put("moipAccount", moipAccount);

Map<String, Object> refundMoipAccount = new HashMap<>();
refundMoipAccount.put("amount", "500");
refundMoipAccount.put("refundingInstrument", refundingInstrument);

Map<String, Object> newRefund = Moip.API.refunds().refundPayment(refundMoipAccount, "payment_id", setup);
```

***

### Refund order

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

#### Refund to credit card
```java
Map<String, Object> newRefund = Moip.API.refunds().refundOrder("order_id", setup);
```

#### Refund to bank account
```java
Map<String, Object> taxDocument = new HashMap<>();
taxDocument.put("type", "CPF");
taxDocument.put("number", "57390209674");

Map<String, Object> holder = new HashMap<>();
holder.put("fullname", "Jose Silva");
holder.put("taxDocument", taxDocument);

Map<String, Object> bankAccount = new HashMap<>();
bankAccount.put("type", "CHECKING");
bankAccount.put("bankNumber", "001");
bankAccount.put("agencyNumber", 4444444);
bankAccount.put("agencyCheckNumber", 2);
bankAccount.put("accountNumber", 1234);
bankAccount.put("accountCheckNumber", 1);
bankAccount.put("holder", holder);

Map<String, Object> refundingInstrument = new HashMap<>();
refundingInstrument.put("method", "BANK_ACCOUNT");
refundingInstrument.put("bankAccount", bankAccount);

Map<String, Object> refundBankAccount = new HashMap<>();
refundBankAccount.put("refundingInstrument", refundingInstrument);

Map<String, Object> newRefund = Moip.API.refunds().refundOrder(refundBankAccount, "order_id", setup);
```

#### Refund to Moip account
```java
Map<String, Object> moipAccount = new HashMap<>();
moipAccount.put("id", "moip_account_id");

Map<String, Object> refundingInstrument = new HashMap<>();
refundingInstrument.put("method", "MOIP_ACCOUNT");
refundingInstrument.put("moipAccount", moipAccount);

Map<String, Object> refundMoipAccount = new HashMap<>();
refundMoipAccount.put("amount", "500");
refundMoipAccount.put("refundingInstrument", refundingInstrument);

Map<String, Object> newRefund = Moip.API.refunds().refundOrder(refundMoipAccount, "order_id", setup);
```

***

### Get refund

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> getResponse = Moip.API.refunds().get("refund_id", setup);
```

***

### List refunds of a payment

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> listPaymentRefundResponse = Moip.API.refunds().listPaymentRefunds("payment_id", setup);
```

***

### List refund of a order

| Authorization | able |
| :---: | :---: |
| Basic Auth | ✅ |
| OAuth | ✅ |

```java
Map<String, Object> listOrderRefundsResponse = Moip.API.refunds().listOrderRefunds("order_id", setup);
```