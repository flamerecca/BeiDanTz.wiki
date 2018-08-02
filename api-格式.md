# 認證方式
jwt 認證

# 問題

## 請求問題
api 端點：`http:xx/api/question`

method: GET

## 回傳問題
回傳問題格式：

使用 json 格式，
* `id`：字串，使用uuid-4
* `vocabularyId`：數字，題目對應的單字編號
* `content`：字串，題目內容
* `options`：陣列，答案可能選項。數字可能為二到多個不等。
* `answer`：字串，答案內容，為`options`內其中一個成員。

範例：
```json
{
  "id": "9d904d25-02f9-4e87-a03b-8099b673761c",
  "vocabularyId": 3,
  "content": "abdomen",
  "options": [
    "大約",
    "帳目",
    "下腹",
    "累積"
  ],
  "answer": "下腹"
}
```

# 答案

## 回傳答案

api 端點：`http:xx/api/answer`

method: POST

回傳格式：

範例：
```json
{
  "id": "9d904d25-02f9-4e87-a03b-8099b673761c",
  "vocabularyId": 3,
  "userId": 1001,
  "answerStatus": 3
}
```

## 答案狀況

