# API 키 설명
### 

<details>
<summary>API 키 구조</summary>
<div>

- API 키는 **실서비스용 API키**와 **테스트용 API키**로 구분
- API 키는 중복되지 않도록 함
- 실서비스용 API 키와 테스트용 API 키는 각각 시크릿 키와 클라이언트 키 쌍으로 구성, 각각의 키는 39자리 문자열로 생성
    - 시크릿 키
        - 구미 페이먼츠 API를 호출할 때 사용
        - `sk_`가 맨 앞에 있음
    - 클라이언트 키
        - 브라우저에서 구미 페이먼츠 SDK를 초기화할 때 사용
        - `ck_`가 맨 앞에 있음

</div>
</details>

<details>
<summary>API 키 예시</summary>
<div>

- 테스트용 API 키 쌍
    - 시크릿 키 : `test_sk_UUID`
    - 클라이언트 키 : `test_ck_UUID`
- 실서비스용 API 키  쌍
    - 시크릿 키 : `live_sk_UUID`
    - 클라이언트 키 : `live_ck_UUID`

UUID는 36자리

</div>
</details>

<br>
<img width="1002" alt="스크린샷 2024-01-10 오후 4 51 23" src="https://github.com/gusals00/gumi-payments/assets/76422685/a715a28c-7a06-4a41-8128-a44f24cc33ff">


# API 키 발급 테스크
<br>

<details>
<summary>테스트용</summary>
<div>

**시스템**

- API키 발급
    - **서브 시스템**
        - API키 발급
            - **유스 케이스**
                - 테스트용 API키 발급

### 테스트용 API키 발급 흐름

로그인(계정 생성) 이후 → 테스트용 API키 발급 요청 → 발급

### 테스트용 API 키 발급

- API 키를 발급한다.
    - 계정이 생성된 이후에 최초 1회 API키 발급이 가능하다.
- 발급된 API 키를 암호화한다
    - 발급된 API는 암호화는 가능하지만, 암호화된 API는 복호화가 불가능하다.
- 암호화된 API키를 저장한다.
    - 테스트용 API 키는 계정당 1개의 API 키 쌍만 가진다.
</div>
</details>
<br>

<details>
<summary>실서비스용</summary>
<div>

**시스템**

- API키 발급
    - **서브 시스템**
        - API키 발급
            - **유스 케이스**
                - 실서비스용 API키 발급

### 실서비스용 API키 발급 흐름

계약 완료 → 실서비스용 API키 발급 요청 → 발급

### 실서비스용 API 키 발급

- 시스템이 API 키를 발급한다.
    - 계약 완료된 이후에 최초 1회 API키 발급이 가능하다.
- 발급된 API 키를 암호화한다
    - 발급된 API는 암호화는 가능하지만, 암호화된 API는 복호화가 불가능하다.
- 암호화된 API키를 저장한다.
    - 테스트용 API 키는 계약당 1개의 API 키 쌍만 가진다.
</div>
</details>


<br>
<br>

# API 키 발급 event storming
![스크린샷 2023-12-10 오후 9 36 34](https://github.com/gusals00/gumi-payments/assets/76422685/90b57196-93fe-4408-bd4a-979e3c8f15a5)

<br>
<br>

# API 키 발급 협력 다이어그램
<img width="1318" alt="스크린샷 2023-12-11 오후 10 18 14" src="https://github.com/gusals00/gumi-payments/assets/76422685/91982e7f-34f5-4739-96cf-b58ec0380b38">

# API 키 발급 인수조건
**API 키 발급**

- API 키 발급 요청자가 API 키 발급 요청 시, API 키를 발급한다.
- API키 발급 조건을 만족하지 못하면 API키를 발급하지 않고 발급 조건이 올바르지 않다는 예외를 전달