## 추가할 Entity
- [ ] 회원 등급(BRONZE, SILVER, GOLD)
- Enum 아닌 테이블로 빼서 업데이트 용이하게
- 회원별 할인/적립금 정책
- [ ] 환불
- orderItem(주문 상품)과 관계
- [ ] 리뷰 사진
- [ ] 적립금

## 멀티모듈 구조 개선
![image](https://user-images.githubusercontent.com/26399303/230787778-fffaaf3e-ee44-453f-b610-0059bd7f03e3.png)
- 현재 구조는 모든 모듈이 core module을 사용
- (문제) core에 **공통으로 필요하지 않는 로직**이 추가 됨
    - ex) core에 Entity 및 서비스를 가지게 함 -> api-server용 조회를 위한 로직 등이 추가 됨
- (문제) core의 모든 **의존성**이 공통 모듈로부터 가져오게 될 것
    - 불필요한 의존성은 존재하지 않는지
- gradle의 implementation, api의 차이를 구분하고 활용할 필요

- 참조
    - https://techblog.woowahan.com/2637