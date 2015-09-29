### 取得縣市列表

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | area_getListCity |

**Example**

```json
{
  "act": "area_getListCity"
}
```

**Response**

```json
[
    {
        "0": "1",
        "1": "\u65b0\u5317\u5e02",
        "cityId": "1",
        "cityName": "\u65b0\u5317\u5e02"
    },
    {
        "0": "2",
        "1": "\u6843\u5712\u5e02",
        "cityId": "2",
        "cityName": "\u6843\u5712\u5e02"
    },
    {
        "0": "3",
        "1": "\u65b0\u7af9\u7e23",
        "cityId": "3",
        "cityName": "\u65b0\u7af9\u7e23"
    },
    {
        "0": "4",
        "1": "\u82d7\u6817\u7e23",
        "cityId": "4",
        "cityName": "\u82d7\u6817\u7e23"
    },
]
```

### 取得鄉鎮列表

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Description|
| ------------- | ------------- | ------------- |
| act | string | area_getListTown |
| cityId | string | |

**Example**

```json
{
  "act": "area_getListTown",
  "cityId": "E"
}
```

**Response**

```json
[
    {
        "0": "260",
        "1": "E",
        "2": "\u5b9c\u862d\u5e02",
        "cityId": "E",
        "townId": "260",
        "townName": "\u5b9c\u862d\u5e02"
    },
    {
        "0": "261",
        "1": "E",
        "2": "\u982d\u57ce\u93ae",
        "cityId": "E",
        "townId": "261",
        "townName": "\u982d\u57ce\u93ae"
    },
    {
        "0": "262",
        "1": "E",
        "2": "\u7901\u6eaa\u9109",
        "cityId": "E",
        "townId": "262",
        "townName": "\u7901\u6eaa\u9109"
    },
    {
        "0": "263",
        "1": "E",
        "2": "\u58ef\u570d\u9109",
        "cityId": "E",
        "townId": "263",
        "townName": "\u58ef\u570d\u9109"
    },
    {
        "0": "264",
        "1": "E",
        "2": "\u54e1\u5c71\u9109",
        "cityId": "E",
        "townId": "264",
        "townName": "\u54e1\u5c71\u9109"
    },
]
```