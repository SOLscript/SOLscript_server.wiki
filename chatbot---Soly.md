# Chatbot


### **POST**: 취향조사
> ## /dialogflow


## 

> ``request``   

```
{  
  queryTxt: "WELCOME"    // WELCOME이라고 발화를 던지면 취향조사를 시작함. 그 이후로 3번에 걸쳐서 챗봇과 취향에대해 대화하면 됨.
  sessionId: "동일한 세션을 보내야 챗봇이 사용자를 인식함."
}
```

> ``response``  

```
// 200 ok 
{
  message: "선호하는 구독 서비스의 스타일은 어떤 느낌인가요? (ex, 신박한, 정갈한, 개인맞춤, 디자인적인, 기능적인)"
}
---
---



### **POST**: 발화
> ## /dialogflow


## 

> ``request``   

```
```
{  
 queryTxt : "챗봇에게 발화 던지기"
}
```

> ``response``  

```
// 200 ok 
{
  message: "대답"
}
---

