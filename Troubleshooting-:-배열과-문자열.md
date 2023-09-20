## 문자열
### 문제

> 
```java
if (c.length() == 1) {
			//출력 ("알파벳 하나만 입력해야 합니다!")
			System.out.println("알파벳 하나만 입력해야 합니다!");
		}
```

- c.length()에 빨간 밑줄이 쳐지는 문제 발생
-> `Cannot invoke length() on the primitive type char`

### 해결
- 알고 보니 c는 char 타입이었다고... -> String 타입에서 length() 사용 가능

### 고찰
- 변수 타입을 제대로 보지 않았다.

---
계속 추가 예정...