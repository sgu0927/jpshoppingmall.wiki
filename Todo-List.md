## 추가할 컴포넌트
- 다중 인스턴스 환경을 테스트하기 위해 클라우드 사용이 필요
    - Docker로 로컬에 다 띄우기엔 너무 느림
    - 무료 크레딧은 한정적이므로 최대한의 구조를 갖추고 진행
    - 클라우드의 핵심 중 하나는 사용 비용 절감
### Load Balancer
- [ ] HAProxy, Nginx 관련 서치
### Monitoring
- [ ] 로그 모니터링, 분석
- [ ] Kafka 모니터링, 분석
### 부하 테스트

## 추가할 Entity
- [ ] 회원 등급(BRONZE, SILVER, GOLD)
- Enum 아닌 테이블로 빼서 업데이트 용이하게
- 회원별 할인/적립금 정책
- [ ] 환불
- orderItem(주문 상품)과 관계
- [ ] 리뷰 사진
- [ ] 적립금
- [ ] 이벤트
- [ ] 알림(notification)

## 개선/추가 기능
### 검색
- [ ] MySQL의 LIKE문의 성능 확인
- [ ] 검색 엔진으로 활용할 기술 스택 조사(ElasticSearch 등)
### 캐시
- [ ] 캐시 적용 범위 설정
- [ ] Cache 정책 수립(Evict, Timeout 등)
- [ ] Session, Cache 서버 분리
### 알림 기능
- https://github.com/sgu0927/jpshoppingmall/issues/5
- [ ] 마이페이지 알림 설정 구현 
- [x] 알림에 적합한 기술 서치
### Admin 페이지
- [ ] 모든 Entity CRUD
- [ ] 서버 모니터링 도구
- [ ] 권한 설정
### Batch
- [ ] Failure 정책 수립, 구현
#### 프론트(우선순위 하)
- [ ] 디자인 티몬/쿠팡처럼 개선
- [ ] css placing 개선
- [ ] 로고 만들기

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

## 테스트 코드
- [ ] 테스트 커버리지 목표 수립

## 리팩토링