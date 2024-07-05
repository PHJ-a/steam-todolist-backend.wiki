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
| id | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| userId | number | 유저 id ( 스팀아이디 아님 ) |
| achievementId | number | 도전과제 아이디 |

#### _응답 예시_

단일 객체

```javascript
{
     id: 2,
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
| id | number | todo id |
| start | date | todo 시작일 |
| end | date or null | 완료일일, 미완료시 null |
| isFinished | boolean | 완료는 true |
| userId | number | 유저 id ( 스팀아이디 아님 ) |
| achievementId | number | 도전과제 아이디 |

#### _응답 예시_

배열 안에 여러 객체

```javascript
[
    {
        id: 2,
        start: "2024-07-04T08:51:38.256Z",
        end: null,
        isFinished: false,
        userId: 1,
        achievementId: 83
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
| id | number | todo id |
| gameName | string | 게임 이름 |
| gameId | number | 게임 id |
| achieveTag | string | 도전과제 apiname |
| achieveName | string | 도전과제 제목 |
| achieveDescription | string | 도전과제 세부 설명 |
| achieveIcon | string | 도전과제 아이콘 url |
| start | Date | todo 시작일 |
| achieveId | number | 도전과제 id |
| completedRate | string | 모든 유저의 도전과제 완료율(소숫점 두자리) |

#### _응답 예시_

객체

```javascript
{
    id: 3,
    gameName: "Sid Meier's Civilization VI",
    gameId: 289070,
    achieveTag: "NEW_ACHIEVEMENT_4_20",
    achieveName: "춤 없는 혁명",
    achieveDescription:"플레이어 정부 변경",
    achieveIcon: "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/289070/c29e93fd82f9033ea2029b866c5bc29f1813d649.jpg",
    start: "2024-07-04T10:04:45.152Z",
    achieveId: 84,
    completedRate: "74.90"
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
| id | number | 삭제된 todo id |

#### _응답 예시_

객체

```javascript
{
    id: 3,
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
| id | number | 업데이트된 todo id |


#### _응답 예시_

##### 성공

```javascript
{
     id: 2,
}
```

##### 실패
```javascript
{
   msg: '해당 도전 과제는 완료되지 않았습니다. 게임에서 완료됐는지 확인해 주세요.'
}
```
