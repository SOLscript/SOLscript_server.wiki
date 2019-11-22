# base url : 127.0.0.1

# 카테고리

### **GET**: 카테고리별로 구독서비스 나열
> ## /search/:category


## 

> ``reqest``   

```
{  
 category : "digital",
 sort:"like" //like, 가나다
}
```

> ``response``  

```
// 200 ok 
{
  message:"success",
  data:{
     subData: 
     [
         {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :false,
            likeCount :23,
        },
        {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :true,
            likeCount :123,
        },
        {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :false,
            likeCount :232,
        }
    ]
 }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

###  **GET**: 검색
> ## /search?word=강아지


> ``reqest``   

```
{  
 word: "강아지",
 // sort:"like" //like, 가나다
}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:{
     subData: 
     [  
         {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :false,
            likeCount :23,
        },
        {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :true,
            likeCount :100,
        }   
    ]
 }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---
---

# 구독 게시물

### **GET**: 구독 서비스 상세 페이지
> ## /detail/:title


## 

> ``reqest``   

```
{  
 title : "vibe",
}
```

> ``response``  

```
// 200 ok 
{
  message:"success",
  data:{
    imgURL : "http:naver.com",
    title : "bibe",
    subTitle: "음악추천 서비스",
    content:"블라블라",
    category:"digital",
    info:[
        {
            subName:"1개월구독",
            price:25000
        },
        {
            subName:"3개월구독",
            price:75000
        }
    ],
    subURL:"https://www.youtube.com",

 }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

### **GET**: 찜하기 
// title값을 넘겨주면 db에서 like값이 true가 됨.

> ## /detail/:title


## 

> ``reqest``   

```
{  
 title : "vibe",
}
```

> ``response``  

```
// 200 ok 
{
  message:"success",
  data:{
    
  }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---
---

# 내 구독 관리

###  **GET**: 날짜별 검색
> ## /mypage/sublist?date=20191122


> ``reqest``   

```
{  
 date: 20191122
 // sort:"like" //like, 가나다
}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:
  {         
      subData:
      [
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          },
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          }
      ],
      totalPrice: 600000
  }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

### **GET**: 구독 서비스 상세 페이지
> ## /detail/:title


## 

> ``reqest``   

```
{  
 title : "vibe",
}
```

> ``response``  

```
// 200 ok 
{
  message:"success",
  data:{
    imgURL : "http:naver.com",
    title : "bibe",
    subTitle: "음악추천 서비스",
    content:"블라블라",
    category:"digital",
    info:[
        {
            subName:"1개월구독",
            price:25000
        },
        {
            subName:"3개월구독",
            price:75000
        }
    ],
    subURL:"https://www.youtube.com",

 }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---
---

# 내 구독 관리

###  **GET**: 날짜별 검색
> ## /mypage/search?date=20191122


> ``reqest``   

```
{  
 date: 20191122
 // sort:"like" //like, 가나다
}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:
  {         
      subData:
      [
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          },
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          }
      ],
      totalPrice: 600000
  }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

###  **POST**: 사용량 분석
> ## /mypage/usage


> ``reqest``   

```
{
	"screenTime":
	{
		"youtube":2000,
		"wave":12000
	}	
}
```

> ``response``

```
// 200 ok 
{
    "message": "success",
    "data":{
        "usage": [
            {
                "name": "youtube",
                "time": {
                    "7": 0,
                    "8": 0,
                    "9": 0,
                    "10": 0,
                    "11": 16000
                }
            },
            {
                "name": "wave",
                "time": {
                    "7": 0,
                    "8": 0,
                    "9": 0,
                    "10": 0,
                    "11": 96000
                }
            }
        ]
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

###  **GET**: 전체 구독 내역
> ## /mypage/sublist


> ``reqest``   

```
{  

}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:
  {         
      subData:
      [
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          },
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          }
      ],
      totalPrice: 600000
  }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

###  **GET/POST**: 사용량 분석
> ## /mypage/sublist


> ``reqest``   

```
{  

}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:
  {         
      subData:
      [
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          },
          {
            imgURL : "http:naver.com",
            title : "bibe",
            type: "weekly",
            price: 25500,
          }
      ],
      totalPrice: 600000
  }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---
---

# 추천 

###  **GET**: 추천 구독 리스트
> ## /recognize


> ``reqest``   

```
{  

}
```

> ``response``

```
// 200 ok 
{
  message:"success",
  data:{
     subData: 
     [  
         {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :false,
            likeCount :23,
        },
        {
            imgURL : "http:naver.com",
            title : "bibe",
            subTitle: "음악추천 서비스",
            like :true,
            likeCount :100,
        }   
    ]
 }
}

// 409
{
  message:"invaild data",
  data:{

  }
}

// 500
{
  message:"server error",
  data:{

  }
}
```

---

