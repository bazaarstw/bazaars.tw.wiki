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

### 取得店家詳細資料

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | store_getDetail |
| storeId | integer | |

**Example**

```json
{
  "act": "store_getDetail",
  "storeId": 1
}
```

**Response**

```json
{
    "desc": [
        {
            "createDT": "2015-10-08 15:30:12",
            "descContent": "",
            "descKey": "phone",
            "descValue": "03-9321568",
            "storeDescId": "6",
            "storeId": "3",
            "updateDT": "2015-10-08 15:30:12"
        },
        {
            "createDT": "2015-10-08 15:30:13",
            "descContent": "Facebook",
            "descKey": "link",
            "descValue": "https://www.facebook.com/xingfu201409?fref=ts",
            "storeDescId": "7",
            "storeId": "3",
            "updateDT": "2015-10-08 15:30:13"
        }
    ],
    "farmer": [],
    "info": [
        {
            "address": "\u5fa9\u8208\u91cc\u5973\u4e2d\u8def2\u6bb5366\u865f1\u6a13",
            "city": "18",
            "content": "\u751f\u6d3b\u4e2d\uff0c\u5403\u9032\u8eab\u9ad4\u88e1\u7684\u98df\u7269\uff0c\u600e\u6a23\u9078\u64c7\u624d\u662f\u5c0d\u7684\u5462\uff1f\u98df\u5b89\u7684\u554f\u984c\u53ca\u5bb6\u4eba\u7684\u5065\u5eb7\u8ab0\u4f86\u628a\u95dc\u5462\uff1f\u65bc\u662f\uff0c\u6211\u5011\u8a8d\u771f\u7684\u627e\u5c0b\u53f0\u7063\u5404\u5730\u7684\u5b89\u5fc3\u98df\u6750\uff0c\u7b2c\u4e00\u7dda\u76f4\u63a5\u8207\u751f\u7522\u8005\u5c0d\u8ac7\uff0c\u8d70\u8a2a\u5be6\u969b\u88fd\u4f5c\u7684\u6d41\u7a0b\uff0c\u7528\u5fc3\u66ff\u6d88\u8cbb\u8005\u628a\u95dc\uff0c\u5805\u6301\u6c92\u6709\u5316\u5b78\u6dfb\u52a0\u7269\u3001\u9632\u8150\u5291\u2026\u7b49\uff0c\u8b93\u5bb6\u88e1\u7684\u6bcf\u500b\u4eba\u90fd\u80fd\u5403\u7684\u5b89\u5fc3\uff01",
            "createDT": "2015-07-27 00:00:00",
            "fullAddress": "\u5b9c\u862d\u7e23\u5b9c\u862d\u5e02\u5fa9\u8208\u91cc\u5973\u4e2d\u8def2\u6bb5366\u865f1\u6a13",
            "latitude": "25",
            "longitude": "122",
            "memberId": "23",
            "storeId": "3",
            "storeImg": "_files/stores/stores_default.jpg",
            "storeName": "\u5e78\u798f\u6ecb\u5473",
            "town": "343",
            "updateDT": "2015-10-08 15:30:12"
        }
    ],
    "isSuc": true,
    "msg": "\u5e97\u5bb6\u8cc7\u6599\u67e5\u8a62\u6210\u529f\uff01"
}
```