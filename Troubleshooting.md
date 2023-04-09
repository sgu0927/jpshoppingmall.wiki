## :heavy_exclamation_mark: 여러 서버의 구매 수량 증가 시도
### 구매 수량 쓰기
![multiple_server_purchase_count_problem](https://user-images.githubusercontent.com/26399303/230777172-9f44558e-ba3e-46ea-b524-51e096df3b3e.png)
- Batch 작업 후 삭제 이유
    - History 테이블이 계속해서 커지면 문제가 됨
    - count 정보 자체는 orderItem 테이블에 남아있음
### 문제점
```
// 구매 수량 증가 이벤트 수신
1. 해당 상품의 total count 조회
2. 현재 구매 개수 조회 (해당 상품 구매 History count sum + 구매 수량의 count)
3. total count >= 현재 구매 개수 + 이벤트의 count 일 경우 History Insert
```
- 서버 부하 분산과 고가용성을 위해 scale-out을 한 경우 consumer group에서 여러 서버들이 이벤트를 나눠 수신하게 되고, 1~3의 과정을 동시에 시도하게 됨
```
// 서버1, 서버2가 같은 상품의 구매 수량 증가 이벤트를 수신
// 서버1 count + 서버2 count + 현재 해당 상품 count > total count
1. 서버1, 서버2는 3의 유효성 검증을 통과했다.
2. 따라서 서버1, 서버2는 동시에 History Insert를 할 것이고 아무 문제 없이 저장된다.
3. 구매 수량을 후에 확인했을 때 가진 재고를 초과하는 구매가 승인된다.
```
- 구매가 취소되더라도 재고를 초과하는 구매 승인은 이루어지지 않는 것이 좋다.
### 접근 방법
- scale-out의 포기는 감수할 손해가 크다고 판단
- Redis는 싱글 스레드 기반으로 데이터 처리(But 커널 레벨에서는 쓰레드 풀 이용)
    - Multi, Exec을 이용한 트랜잭션 처리 -> 그러나 Redis에 있는 데이터 한정
### 결론
- 분산 서버에서의 동시성 제어가 필요했고 `Redisson`을 찾게됨
- `Redisson`이란 pub-sub 기반으로 Lock 구현을 제공, pub-sub 구조라 spin lock을 사용하지 않음
- 주의할 점
    - getLock에 이용되는 name은 해당 Redis에 이미 사용중인 key라면 에러
    - Spring Boot와 `redisson-spring-boot-starter`의 버전 호환에 유의(https://github.com/redisson/redisson/tree/master/redisson-spring-boot-starter)
