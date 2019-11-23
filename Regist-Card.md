# Card


### **POST**: 카드등록
> ## /regist/shinhanCard


## 

> ``request``   

```
{  
    cardNoEnc: "카드번호",
    passwd = "카드비번",
    validTrm = "유효기간",
    cvv2 = "cvc번호"
}
```

> ``response``  

```
// 200 ok 
{
	"dataHeader":{
		"successCode":"0",
		"resultCode":"0004",
		"reqKey":null,
		"resultMessage":"성공적으로 조회 되었습니다."
	},
	"dataBody":{
			"resCd":"0004
	}
}
```
