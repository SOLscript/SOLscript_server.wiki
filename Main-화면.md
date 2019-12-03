
## 홈화면 추천 구독서비스 2개
> Context-type : application/json
```http
GET /home
```
\
[]()
**Response**
> Sucess
```json
{
    "message": "success",
    "data": {
        "recommands": [
            {
                "title": "풀무원",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574519728123.png",
                "subTitle": "식료품 정기배송",
                "_id": "5dd943b0ceac698b234c76fa"
            },
            {
                "title": "Google Cloud",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574507149865.jpeg",
                "subTitle": "무료로 즐기는 저장공간",
                "_id": "5dd9128d7b70d28494e834bf"
            }
        ]
    }
}
```
\
[]()
> Fail : 409
```json
{
  "message": "invaild data",
  "data": {

  }
}
```
> Fail : 500
```json
{
  "message": "server error",
  "data": {

  }
}
```
---
\
\
[]()
## 간략한 이번달 총 사용금액
> Context-type : application/json
```http
GET /home/total
```
\
[]()
**Response**
> Sucess
```json
{
    "message": "success",
    "data": {
         "totalPrice": 38800
     }
}
```
\
[]()
> Fail : 409
```json
{
  "message": "invaild data",
  "data": {

  }
}
```
> Fail : 500
```json
{
  "message": "server error",
  "data": {

  }
}
```
---
\
\
[]()
## 간략한 사용량 분석
> Context-type : application/json
```http
GET /home/usage
```
\
[]()
**Resonse**
> Sucess
```json
{
    "message": "success",
    "data": {
        "usage": [
            {
                "title": "Youtube",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574506673972.png",
                "price": 20000,
                "type": "month",
                "score": -46
            },
            {
                "title": "NAVER Cloud",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574506673972.png",
                "price": 20000,
                "type": "month",
                "score": -67
            },
            {
                "title": "Netflix",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574506673972.png",
                "price": 20000,
                "type": "month",
                "score": -88
            },
            {
                "title": "풀무원",
                "image": "https://modoctest.s3.ap-northeast-2.amazonaws.com/1574507027962.jpeg",
                "price": 5000,
                "type": "month",
                "score": 20
            }
        ]
    }
}
```
\
[]()
> Fail : 409
```json
{
  "message": "invaild data",
  "data": {

  }
}
```
```json
> Fail : 500
{
  "message": "server error",
  "data": {

  }
}
```



