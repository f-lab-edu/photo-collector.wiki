## 💥AS-IS

**[Business]**

* 기본 메인 페이지에 Unsplash API가 제공하는 새로운 이미지 리스트를 Recyclerview에 나열한다.

**[Tech]**

* 한꺼번에 list를 불러와 화면에 표시할 때 불필요한 리스소를 낭비하게 된다.

* Unsplash API는 50개 이상의 데이터를 동시에 호출하는 것을 지원하지 않기 때문에 데이터 양이 많을 때 통신이 불안정해진다.

<br><br>

## 💭Challenge

* `RemoteMediator`를 구현하는 공식 메뉴얼을 따라, 로컬 Room DB와 네트워크 호출에서 데이터를 load 하도록 구성 변경하여 동시에 페이징이 가능하게 하였다. <br> 이를 통해 로컬 DB 캐시에서 UI를 구동하고 더 이상 데이터가 없을 때만 네트워크 요청으로 새로운 데이터를 load 한다.

<br>

![image](https://github.com/user-attachments/assets/5d57facf-89f9-4f35-b9cf-408c9d9085cb)

> 이미지 출처 : https://developer.android.com/topic/libraries/architecture/paging/v3-network-db?hl=ko

<br><br>

## 💡TO-BE

* 네트워크 요청 중복을 유연하게 처리하므로, 사용자의 대역폭이 넓어지고 오프라인 지원이 가능해지면서 **사용자 경험이 향상**되었습니다.

* `Paging3`로 페이징 처리를 수행할 때, **리소스를 절약하면서 올바르게 Pagination 하는 방법**에 대해 알게 되었습니다.
