# Think
* 데이터 전송은 크게 두가지다.
1. 응답하거나  
2. 요청하거나   

* Characteristic :  
1. `Response` does not need the other `Answer`.  
2. `Request` needs `Answer` or not.   
    *  `Retransmittion`(optional), `Answer Time-out`(optional), `response check`(nessary)

![image](https://user-images.githubusercontent.com/18367863/144337164-7095947b-6efc-4dc0-8c7c-c5ae0252aa1b.png)

## 사용자 
1. 사용자는 전송하고 싶을 떄 전송해야 한다.
  * 사용자가 전송요청을 하면 파라미터를 초기화 하고 전송
  * 