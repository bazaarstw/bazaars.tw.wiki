### 取得跑馬燈資料

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Required | Description|
| ------------- | ------------- | ------------- | ------------- |
| act | string | v | news_getLimitData |
| limitCnt | integer | v | |

**Example**

```json
{
  "act": "news_getLimitData",
  "limitCnt": 1
}
```

**Response**

```json
[
    {
        "address": "\u9032\u58eb\u8def26-1\u865f",
        "city": "E",
        "content": "\u6d3b\u52d5\u5167\u5bb9\uff1a\r\nhttps://www.facebook.com/yilancypress/photos/a.336225349799335.81607.309388925816311/894848737270324/?type=3\r\n\r\n\u7dda\u4e0a\u5831\u540d\uff1a\r\nhttps://goo.gl/IVt8qw\r\n",
        "createDT": "2015-09-27 00:00:00",
        "endDT": "2015-09-27 16:00:00",
        "memberId": "1",
        "newsId": "8",
        "startDT": "2015-09-27 14:00:00",
        "title": "\u3014\u6751\u843d\u7f8e\u5b78\u3002\u5973\u8fb2\u6211\u5102\u3015\u56de\u52307760101",
        "town": "260",
        "updateDT": "2015-09-27 00:00:00"
    }
]
```