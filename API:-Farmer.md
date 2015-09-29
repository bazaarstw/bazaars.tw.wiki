### 搜尋農夫列表

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Required | Description|
| ------------- | ------------- | ------------- | ------------- |
| act | string | v | food_getFarmerList |
| page | integer | v | |
| pageNumber | integer | v | |
| classId | integer | optional | 有在此食材分類的農夫 |
| itemId | integer | optional | 有種此食材的農夫（未完成） |
| city | integer | optional | （未完成） |
| town | integer | optional | （未完成） |

**Example**

```json
{
  "act": "food_getFarmerList",
  "page": 1,
  "pageNumber": 10,
  "classId": 7
}
```

**Response**

```json
{
    "list": [
        {
            "address": null,
            "city": null,
            "content": "\u4e0d\u7528\u8fb2\u85e5\u3001\u4e0d\u7528\u5316\u5b78\u6027\u80a5\u6599\u7684\u751f\u614b\u53cb\u5584\u8015\u4f5c",
            "createDT": "2015-09-03 00:53:55",
            "farmerId": "17",
            "fbRss": "https://www.facebook.com/mingyue",
            "memberId": "23",
            "name": "\u6719\u6708\u7c73",
            "parentClassPath": "\u8fb2\u7522/\u7a40\u985e",
            "town": null,
            "updateDT": "2015-09-17 09:12:26",
            "viewsNum": "0"
        },
        {
            "address": null,
            "city": null,
            "content": "\u6211\u53eb\u5c0f\u9db9",
            "createDT": "2015-09-23 22:23:56",
            "farmerId": "21",
            "fbRss": "",
            "memberId": "33",
            "name": "\u5c0f\u9db9\u7c73(\u8b1d\u4f73\u73b2)",
            "parentClassPath": "\u8fb2\u7522/\u7a40\u985e",
            "town": null,
            "updateDT": "2015-09-29 17:14:02",
            "viewsNum": "0"
        }
    ],
    "listCnt": 2
}
```

### 取得農夫個人資訊

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Required | Description|
| ------------- | ------------- | ------------- | ------------- |
| act | string | v | farmer_getDetail |
| farmerId | integer | v | |

**Example**

```json
{
  "act": "farmer_getDetail",
  "classId": 7
}
```

**Response**

```json
{
    "desc": [
        {
            "createDT": "2015-09-03 02:38:03",
            "descContent": "",
            "descKey": "phone",
            "descValue": "0917789456",
            "farmerDescId": "188",
            "farmerId": "17",
            "updateDT": "2015-09-03 02:38:03"
        },
        {
            "createDT": "2015-09-03 02:38:03",
            "descContent": "",
            "descKey": "email",
            "descValue": "bb@yahoo.com.tw",
            "farmerDescId": "189",
            "farmerId": "17",
            "updateDT": "2015-09-03 02:38:03"
        },
        {
            "createDT": "2015-09-03 02:38:03",
            "descContent": "aaaa",
            "descKey": "link",
            "descValue": "bbbb",
            "farmerDescId": "190",
            "farmerId": "17",
            "updateDT": "2015-09-17 09:12:26"
        },
        {
            "createDT": "2015-09-03 02:39:18",
            "descContent": "",
            "descKey": "email",
            "descValue": "aa@yahoo.com.tw",
            "farmerDescId": "192",
            "farmerId": "17",
            "updateDT": "2015-09-03 02:39:18"
        },
        {
            "createDT": "2015-09-03 02:39:18",
            "descContent": "yahoo",
            "descKey": "link",
            "descValue": "aaaa",
            "farmerDescId": "193",
            "farmerId": "17",
            "updateDT": "2015-09-17 09:12:26"
        },
        {
            "createDT": "2015-09-03 02:42:32",
            "descContent": "",
            "descKey": "phone",
            "descValue": "0917789000",
            "farmerDescId": "194",
            "farmerId": "17",
            "updateDT": "2015-09-03 02:42:32"
        }
    ],
    "info": [
        {
            "address": null,
            "city": null,
            "content": "\u4e0d\u7528\u8fb2\u85e5\u3001\u4e0d\u7528\u5316\u5b78\u6027\u80a5\u6599\u7684\u751f\u614b\u53cb\u5584\u8015\u4f5c",
            "createDT": "2015-09-03 00:53:55",
            "farmerId": "17",
            "fbRss": "https://www.facebook.com/mingyue",
            "fullAddress": null,
            "memberId": "23",
            "name": "\u6719\u6708\u7c73",
            "town": null,
            "updateDT": "2015-09-17 09:12:26",
            "viewsNum": "0"
        }
    ],
    "isSuc": true,
    "item": [
        {
            "itemName": "\u79c8\u7c73"
        }
    ],
    "msg": "\u8fb2\u53cb\u8cc7\u6599\u67e5\u8a62\u6210\u529f\uff01",
    "store": [
        {
            "farmerId": "17",
            "storeFarmerId": "6",
            "storeId": "2",
            "storeImg": "_files/stores/logo_02.jpg",
            "storeName": "\uff08\u6e2c\u8a66\uff09\u9910\u5ef3 B"
        }
    ]
}
```