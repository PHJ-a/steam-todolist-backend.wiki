## Todo 생성하기
도전과제 중 하나를 선택해 Todo를 생성합니다.

### 인증
쿠키 엑세스 토큰

### URL
`POST /todo`
	
### 요청 바디
| 변수명 | 타입 | 설명 | 필수여부 |
| --- | --- | --- | --- |
| id | number | 도전과제 아이디 | O |

```javascript
{
   id : 123
}
```


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| todoId | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| userId | number | 유저 id ( 스팀아이디 아님 ) |
| achievementId | number | 도전과제 아이디 |

#### _응답 예시_

단일 객체

```javascript
{
     todoId: 2,
     start: "2024-07-04T08:51:38.256Z",
     end: null,
     isFinished: false,
     userId: 1,
     achievementId: 83
}
```



## Todo list 가져오기
유저의 Todo를 가져옵니다. 쿼리 파라미터로 미완료 / 완료 todo를 가져올 수 있습니다.

### 인증
쿠키 엑세스 토큰

### URL
`GET /todo`
	
### 요청 쿼리 파라미터
| 변수명 | 타입 | 설명 | 필수여부 |
| --- | --- | --- | --- |
| complete | boolean | 완료한 것만 가져오기 = true, 미완료 = false | X (없으면 전부) |


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| todoId | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| achieveId | number | 도전과제 아이디 |
| achieveName | string | 도전과제 이름 |
| gameId | number | 도전과제의 게임 아이디 |
| gameName | string | 도전과제의 게임 이름 | 

#### _응답 예시_

배열 안에 여러 객체

```javascript
[
   {
        "todoId": 4,
        "start": "2024-07-05T10:39:50.218Z",
        "end": null,
        "isFinished": false,
        "achieveId": 107,
        "achieveName": "최후의 생존자",
        "gameId": 578080,
        "gameName": "PUBG: BATTLEGROUNDS"
    }
]
```

## 특정 Todo 가져오기
지정된 Todo 세부 정보 가져옵니다.

### 인증
쿠키 엑세스 토큰

### URL
`GET /todo/:id`
	
### 요청 파람
| 변수명 | 타입 | 설명 | 필수여부 |
| --- | --- | --- | --- |
| id | number | todo id | O |


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| todoId | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| achieveId | number | 도전과제 아이디 |
| achieveName | string | 도전과제 이름 |
| gameId | number | 도전과제의 게임 아이디 |
| gameName | string | 도전과제의 게임 이름 |
| achieveTag | string | 도전과제 tag |
| achieveDescription | string | 도전과제 조건 |
| achieveIcon | string | 도전과제 이미지 url |
| completedRate | string | 도전과제 달성률 소숫점 2자리 |

#### _응답 예시_

객체

```javascript
{
    "todoId: 4,
    "start": "2024-07-05T10:39:50.218Z",
    "end": null,
    "isFinished": false,
    "achieveId": 107,
    "achieveName": "최후의 생존자",
    "gameId": 578080,
    "gameName": "PUBG: BATTLEGROUNDS",
    "achieveTag": "ACHIVE000",
    "achieveDescription": "1위를 10회 달성하십시오.",
    "achieveIcon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/578080/6fe6eb30662d0d10b2a53e3c58aa503bd7b34d02.jpg",
    "completedRate": "20.32"
}
```



## Todo 삭제하기
지정된 Todo 삭제

### 인증
쿠키 엑세스 토큰

### URL
`DELETE /todo/:id`
	
### 요청 파람
| 변수명 | 타입 | 설명 | 필수여부 |
| --- | --- | --- | --- |
| id | number | todo id | O |


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| todoId | number | 삭제된 todo id |

#### _응답 예시_

객체

```javascript
{
    todoId: 3,
}
```




## Todo 완료하기
도전과제 중 하나를 골라 Todo를 완료합니다. 
단 버튼 클릭은 바로 완료 처리가 아니라 스팀에서 현재 유저의 정보를 가져와서 해당도전과제가 완료 되었는지 확인 후 완료합니다.

### 인증
쿠키 엑세스 토큰

### URL
`PATCH /todo/:id`
	
### 요청 파람
| 변수명 | 타입 | 설명 | 필수여부 |
| --- | --- | --- | --- |
| id | number | 도전과제 아이디 | O |


### 응답
| 변수명 | 타입 | 설명 |
| --- | --- | --- |
| todoId | number | 업데이트된 todo id |


#### _응답 예시_

##### 성공

```javascript
{
     todoId: 2,
}
```

##### 실패
```javascript
{
   msg: "해당 도전과제가 완료되지 않았습니다. 게임에서 완료되었는지 확인해주세요."
}
```
