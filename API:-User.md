### Get user info

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | login_getUserinfo |

**Example**

```json
{
  "act": "login_getUserinfo"
}
```

**Response**

```json
{
    "info": {
        "account": "test@example.com",
        "createDT": "2015-01-01 00:00:00",
        "email": "test@example.com",
        "memberId": "1",
        "phone": "0900",
        "photo": "",
        "registerType": "Web",
        "updateDT": "2015-01-01 00:00:00",
        "username": "test"
    },
    "isLogin": true
}
```