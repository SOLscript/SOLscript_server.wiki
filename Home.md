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
