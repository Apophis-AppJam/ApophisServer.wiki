<br>

|메소드|경로|뷰|요청 사항|
|------|---|---|---|
|POST|/reply/:chatDetailsIdx/0|채팅|이미지가 있는 응답|
|POST|/reply/:chatDetailsIdx/1|채팅|답변을 하나만 보내는 응답|
|POST|/reply/:chatDetailsIdx/3|채팅|답변과 포함해서 단어 세개를 보내는 응답|

> 예시: /reply/1/0 -> 1번째 대화창 응답에 대해 이미지가 포함된 응답을 보낸다

## ↗️ Request Header

```
{
    "Content-Type":"application/json",
    "jwt":"suzie"
}
```
<br>
<br>
<br>

# /reply/:chatDetailsIdx/0

## ↗️ Request Body

form-data
|key|형식|설명|
|------|---|------|
|image|file|사진파일|
|replyString|STRING|채팅|응답이 있다면 함께 보내주세요|
***


## ↘️ Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "이미지 포함된 답변 추가 완료"
}
```
<br>
<br>
<br>

# /reply/:chatDetailsIdx/1

## ↗️ Request Body

```JSON
{
    "replyString":"응 맞아"
}
```
***


## ↘️ Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "답변 추가 완료"
}
```
<br>
<br>
<br>

# /reply/:chatDetailsIdx/3

## ↗️ Request Body

```JSON
{
      "replyString":"나는 이 사랑, 소망, 믿음 세단어가 좋아",
      "word1":"사랑",
      "word2":"소망",
      "word3": "믿음"
}
```

***


## ↘️ Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "단어 포함된 답변 추가 완료"
}
```
|데이터|타입|설명|
|------|---|---|
|replyString|STRING|대답문장|
|word1,word2,word3|STRING|선택 단어 리스트|


### ❌ Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
