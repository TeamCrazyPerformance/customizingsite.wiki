# API Endpoints

API 서버와 프론트를 연결할때 다음 내용을 참고해서 구현해주세요.

### POST /auth/login
이메일과 비밀번호를 보내고 인증에 필요한 JWT 토큰을 받을 수 있습니다.

**요청 파라미터**

|          이름 | 필수여부 |  타입   | 설명                                                                                                                                                           |
| -------------:|:--------:|:-------:| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     `email` | 필수 | string  | 유저의 이메일 주소                                                                     |
|     `password` | 필수 | string  | 유저의 비밀번호                                                                     |

**응답**

```
// 성공시
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}

또는

// 해당 유저 없음
{
    "errorMsg": "Email or Password is invalid"
}
```
___

### POST /user/register
회원가입 요청

**요청 파라미터**

|          이름 | 필수여부 |  타입   | 설명                                                                                                                                                           |
| -------------:|:--------:|:-------:| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     `email` | 필수 | string  | 유저의 이메일 주소                                                                     |
|     `password` | 필수 | string  | 유저의 비밀번호                                                                     |
|     `nickname` | 필수 | string  | 유저의 닉네임                                                                     |

**응답**

```
// 성공시
{
    "message": "Success"
}

또는

// 이미 사용중인 이메일
{
    "errorMsg": "Email already exists"
}
```
___