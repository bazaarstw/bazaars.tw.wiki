### 取得食材分類

`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Required |Description|
| ------------- | ------------- | ------------- | ------------- |
| act | string | v | food_getClassList |
| page | integer | v | |
| pageNumber | integer | v | |
| parentId | integer | optional | 0=第一層總表，1=農產, 2=漁產, 3=畜產 |
| title | | optional | （未完成） |
| city | | optional | （未完成） |
| town | | optional | （未完成） |

**Example**

```json
{
  "act": "food_getClassList",
  "page": 1,
  "pageNumber": 10,
  "parentId": 0
}
```

**Response**

```json
{
    "list": [
        {
            "classImg": "_images/99_df01.jpg",
            "className": "\u8fb2\u7522",
            "classParentId": "0",
            "classPath": "\u8fb2\u7522",
            "foodClassId": "1",
            "parentClassPath": null,
            "subClassCnt": "7"
        },
        {
            "classImg": "_images/99_df01.jpg",
            "className": "\u6f01\u7522",
            "classParentId": "0",
            "classPath": "\u6f01\u7522",
            "foodClassId": "2",
            "parentClassPath": null,
            "subClassCnt": "7"
        },
        {
            "classImg": "_images/99_df01.jpg",
            "className": "\u755c\u7522",
            "classParentId": "0",
            "classPath": "\u755c\u7522",
            "foodClassId": "3",
            "parentClassPath": null,
            "subClassCnt": "0"
        }
    ],
    "listCnt": 3
}
```

### 取得分類食材


`POST /ctrl/Controller.php`

**Parameters**

| Name | Type | Required | Description|
| ------------- | ------------- | ------------- | ------------- |
| act | string | v | food_getListItem |
| classId | integer | v | 食材分類 ID |

**Example**

```json
{
  "act": "food_getListItem",
  "classId": 7
}
```

**Response**

```json
[
    {
        "active": "1",
        "amis_id": null,
        "efish_id": null,
        "foodClassId": "7",
        "foodItemId": "3414",
        "itemName": "\u7cb3\u7c73\uff08\u9ad8\u96c4 145 \u865f\uff09"
    },
    {
        "active": "1",
        "amis_id": null,
        "efish_id": null,
        "foodClassId": "7",
        "foodItemId": "3415",
        "itemName": "\u79c8\u7c73\uff08\u53f0\u4e2d\u79c8 10 \u865f\uff09"
    },
]
```