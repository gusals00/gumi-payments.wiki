## API키 재발급 테스크


<br>

<details>
<summary>테스트용</summary>
<div>

**시스템**

- API키 발급
    - **서브 시스템**
        - API키 발급
            - **유스 케이스**
                - 테스트용 API키 재발급

### 테스트용 API키 재발급 흐름

재발급 요청 → 테스트용 API 키 재발급

### 테스트용 API 키 재발급

- API키를 재발급한다.
    - 이미 키가 발급되어 있는 경우에만 재발급이 가능하다.
    - 테스트용 API키를 발급한다.
- 기존 API키를 삭제한다
    - 테스트용 api 키는 계정당 하나만 존재해야 한다.
- 발급된 API키를 암호화한다.
- 발급된 API키를 저장한다.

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
                - 실서비스용 API키 재발급

### 실서비스용 API키 재발급 흐름

재발급 요청 → 실서비스용 API 키 재발급

### 실서비스용 API 키 재발급

- API키를 재발급한다.
    - 이미 키가 발급되어 있는 경우에만 재발급이 가능하다.
    - 실서비스용 API키를 발급한다.
- 기존 API키를 삭제한다
    - 실서비스용 api 키는 계약당 하나만 존재해야 한다.
- 발급된 API키를 암호화한다.
- 발급된 API키를 저장한다.
</div>
</details>


<br>
<br>


## API키 재발급 event storming
<img width="917" alt="스크린샷 2023-12-10 오후 9 40 50" src="https://github.com/gusals00/gumi-payments/assets/76422685/a3cde1f9-1ecd-4702-b659-faebe15a212a">

<br>
<br>


## API키 재발급 협력 다이어그램
<img width="1352" alt="스크린샷 2023-12-11 오후 10 17 52" src="https://github.com/gusals00/gumi-payments/assets/76422685/dbe4dc25-1a9e-4bea-9833-d4f992e908c0">

<br>
<br>

## API키 재발급 인수조건

**API 키 재발급**

- API 키 재발급 요청자가 API 키 재발급 요청 시, API 키를 재발급한다.
- API키 재발급 조건을 만족하지 못하면 API키를 재발급하지 않고 재발급 조건이 올바르지 않다는 예외를 전달