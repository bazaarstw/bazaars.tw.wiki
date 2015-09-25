### login_webLogin

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | |
| account | string | |
| passwd | string | |

**Example**

```json
{
  "act": "login_webLogin",
  "account": "foo@example.com",
  "passwd": "bar",
}
```

**Response**

```json
{
  "isLogin": true
}
```