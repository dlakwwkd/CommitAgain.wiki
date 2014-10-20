# 들어가며  
* 컨테이너 : 자료를 담는 그릇  
* 반복자 : 자료에 접근하는 포인터  
* algorithm : 컨테이너를 손쉽게 다루는 함수들을 제공  
  
- 시퀸스 컨테이너
	1. vector, list, deque  
	2. 자료 수 적을 때  
- 연관 컨테이너  
	1. map류  
	2. 자료의 수 많을 때  
(multi map 혹은 multi set은 key 값이 중복될 수 있는 것)  

## [ #include <vector> ]
- 자료구조 : 배열 (하지만, 중간에 삭제하면 뒤에 있던 자료가 앞으로 댕겨짐)
	랜덤접근 가능.
	m_ShipList[i] , m_ShipList.at(i) 식의 표현 가능
	Iterpos + 5 ; 식의 표현가능
	reserve(n); 해줘야 복사 방지됨
- 읽기에 특화



```C++
#include<iostream>
int main(){

int a;
}
```