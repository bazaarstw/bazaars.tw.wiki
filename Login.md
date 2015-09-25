### login_webLogin

AJAX 登入

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | login_webLogin |
| account | string | |
| passwd | string | |

**Example**

```json
{
  "act": "login_webLogin",
  "account": "foo@example.com",
  "passwd": "bar"
}
```

**Response**

```json
{
  "isLogin": true
}
```