## Todo 생성하기
도전과제 중 하나를 골라 Todo를 생성합니다.

### 인증
쿠키 엑세스 토큰

### URL
`POST /todo`
	
### 요청 바디
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| id | number | 도전과제 아이디 |

```javascript
{
   "id" : 123
}
```


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| id | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| user_id | number | 유저 id ( 스팀아이디 아님 ) |
| achievement_id | number | 도전과제 아이디 |

#### _응답 예시_

단일 객체

```json
{
     "id": 2,
     "start": "2024-07-04T08:51:38.256Z",
     "end": null,
     "isFinished": false,
     "user_id": 1,
     "achievement_id": 83
}
```



## Todo 가져오기
유저의 Todo를 가져옵니다. 쿼리 파라미터로 미완료 / 완료 todo를 가져올 수 있습니다.

### 인증
쿠키 엑세스 토큰

### URL
`GET /todo`
	
### 요청 쿼리 파라미터
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| complete | boolean | 완료한 것만 가져오기 = true, 미완료 = false |


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| id | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| user_id | number | 유저 id ( 스팀아이디 아님 ) |
| achievement_id | number | 도전과제 아이디 |

#### _응답 예시_

배열 안에 여러 객체

```json
[
    {
        "id": 2,
        "start": "2024-07-04T08:51:38.256Z",
        "end": null,
        "isFinished": false,
        "user_id": 1,
        "achievement_id": 83
    }
]
