## Introduction
Do you want to know what's happening with your business and be notified when an order is created, when a payment is authorized or canceled or when other things happen in your account? So, this page may help you! 🙌📢

## Notification Preference
### Features
<details>
    <summary>Index</summary>

* [Create notification preference](#create-notification-preference)
* [Get notification preference](#get-notification-preference)
* [List notification preferences](#list-notification-preferences)
* [Remove notification preference](#remove-notification-preference)
</details>

#### Create notification preference
```java
List events = new ArrayList();
events.add("ORDER.*");
events.add("PAYMENT.AUTHORIZED");
events.add("PAYMENT.CANCELLED");

Map<String, Object> body = new HashMap<>();
body.put("events", events);
body.put("target", "https://my.site.com/test/receive_notifications");
body.put("media", "WEBHOOK");

Map<String, Object> newPreference = notificationPreference.create(body, setup);
```

***

#### Get notification preference
```java
Map<String, Object> getResponse = notificationPreference.get("notification_preference_id", setup);
```

***

#### List notification preferences
```java
List<Map<String, Object>> listResponse = notificationPreference.list(setup);
```

***

#### Remove notification preference
```java
Map<String, Object> response = notificationPreference.remove("notification_preference_id", setup);
```

## Webhooks
### Features
<details>
    <summary>Index</summary>

* [Get webhook](#get-webhook)
* [List webhooks](#list-webhooks)
</details>

#### Get webhook
> You should send the ID of the resource that you want to check (order, payment, refund, etc).
```java
Map<String, Object> response = webhook.get("resource_id", setup);
```

***

#### List webhooks
```java
Map<String, Object> response = webhook.list(setup);
```