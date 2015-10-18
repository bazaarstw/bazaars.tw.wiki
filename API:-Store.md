### 取得店家列表

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | store_getListData |
| page | integer | |
| pageNumber | integer | |
| city | string | city id |
| town | string | town id |
| storeType | | 無代入則爲不篩選。代入選項：FOODSHOP,SHOP,WEBSHOP(以 "," 分隔) |


**Example**

```json
{
  "act": "store_getListData",
  "page": 1,
  "pageNumber": 1
}
```

**Response**

```json
{
    "list": [
        {
            "address": "\u5b9c\u862d\u5e02\u5973\u4e2d\u8def\u4e09\u6bb5103\u865f",
            "city": "18",
            "content": "",
            "createDT": "2015-10-08 15:32:06",
            "farmerCnt": "0",
            "fullAddress": "\u5b9c\u862d\u7e23\u5b9c\u862d\u5e02\u5b9c\u862d\u5e02\u5973\u4e2d\u8def\u4e09\u6bb5103\u865f",
            "latitude": "25",
            "longitude": "122",
            "memberId": "23",
            "storeId": "7",
            "storeImg": "_files/stores/stores_default.jpg",
            "storeName": "\u9e7f\u91ce\u82d1\u852c\u98df\u6599\u7406\u5eda\u623f",
            "town": "343",
            "updateDT": "2015-10-08 15:32:06"
        }
    ],
    "listCnt": 5
}
```