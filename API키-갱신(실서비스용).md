# API 키 갱신 테스크
<br>

**시스템**

- API키 발급
    - **서브 시스템**
        - API키 발급
            - **유스 케이스**
                - 실서비스용 API키 갱신

### 실서비스용 API키 갱신 흐름

계약 갱신 → api 키 갱신

### 실서비스용 API키 갱신

- API키를 갱신한다.
    - API 키 만료 기간만 연장되고 API키는 변경되지 않는다.
- API키 갱신 알림을 알림 수단으로 보낸다.
    
    

**알림 전송 수단**

- 이메일
<br>
<br>

# API 키 갱신 event storming
<img width="886" alt="스크린샷 2023-12-10 오후 9 42 10" src="https://github.com/gusals00/gumi-payments/assets/76422685/3d64225d-6e78-4102-86ae-a553b6c3d1df">

<br>
<br>

# API 키 갱신 협력 다이어그램
![스크린샷 2023-12-10 오후 9 52 01](https://github.com/gusals00/gumi-payments/assets/76422685/d2457ef6-c9a7-4d9f-b3a7-b88874c6a2a1)
# API 키 갱신 인수조건
**API 키 갱신**

- 구미 페이먼츠 시스템은 계약이 갱신되면 API 키를 갱신한다.


