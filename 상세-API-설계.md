

***


# API 상세 스펙 설명서

## 1. 설문조사 생성 API

**URL** `POST /surveys`

**Request parameters**


```
{
   "title": "설문명"
 , "description": "설문 설명"
 , "objects" : [
      {"type": "text", "description": "설명1", "title": "단답형", "isRequired": true}
    , {"type": "rich_text", "description": "설명2", "title": "장문형", "isRequired": true}
    , {"type": "radio", "description": "설명3", "title": "단일 선택 리스트", "elements": ["element", "element2"], "isRequired": false}
    , {"type": "check_box", "description": "설명4", "title": "다중 선택 리스트", "elements": ["element", "element2"], "isRequired": true}
  ]
}
```


**Response**

```
{
  "code": 200,
  "message": "설문조사 폼이 저장되었습니다."
}
```


* 성공 시 200 Status code(OK)을 반환한다.
* 해당 타입에 해당하는 크기 이상을 지정한 경우 400 Status code를 반환한다. 
* 단일 선택 리스트, 다중 선택 리스트 후보 미 지정 시 400 Status code를 반환한다. 



## 2. 설문조사 수정 API

**URL** `PATCH /surveys/{survey_id}`



```
{
   "version": 1
 , "title": "설문명"
 , "description": "설문 설명"
 , "objects" : [
      {"type": "text", "description": "설명1", "title": "단답형", "isRequired": true}
    , {"type": "rich_text", "description": "설명2", "title": "장문형", "isRequired": true}
    , {"type": "radio", "description": "설명3", "title": "단일 선택 리스트", "elements": ["element", "element2"], "isRequired": false}
    , {"type": "check_box", "description": "설명4", "title": "다중 선택 리스트", "elements": ["element", "element2"], "isRequired": true}
  ]
}
```



**Response**

```
{
  "code": 200,
  "message": "설문조사 수정에 성공했습니다."
}
```


* 성공 시 200 Status code(OK)을 반환한다.
* 해당 설문조사 ID가 없을 시 400 Status code를 반환한다. 
* 해당 설문조사 응답 ID가 없을 시 400 Status code를 반환한다. 
* 설문 받을 항목 일치 검증 실패 시 400 Status code를 반환한다. 
* 설문 받을 항목 순서 검증 실패 시 400 Status code를 반환한다. 
* 유효성 검증 실패 시 400 Status code를 반환한다.
* 필수값 검증 실패 시 400 Status code를 반환한다. 
* 단일 선택 리스트, 다중 선택 리스트 후보 미 지정 시 400 Status code를 반환한다. 



## 3. 설문조사 응답 제출 API

**URL** `POST /surveys/{survey_id}`


```
{
   "objects" : [
      {"type": "text", "id": "dg02k", "content": "단답형"}
    , {"type": "rich_text", "id": "4ggk3", "content": "장문형"}
    , {"type": "radio", "id": "3vjdp", "content": {"selected_element": "2d8g2"}},
    , {"type": "check_box", "id": "ehf20", "content": {"checked_elements": ["fd3g2", ...]}}
    , ...  
  ]
}

```


**Response**

```
{
   "code": "200"
 , "message": "요청 성공"
}
```


* 성공 시 200 Status code(OK)을 반환한다.
* 해당 설문조사 ID가 없을 시 400 Status code를 반환한다. 
* 설문 받을 항목 일치 검증 실패 시 400 Status code를 반환한다. 
* 설문 받을 항목 순서 검증 실패 시 400 Status code를 반환한다. 
* 해당 타입에 해당하는 크기 이상을 지정한 경우 400 Status code를 반환한다. 
* 유효성 검증 실패 시 400 Status code를 반환한다.
* 필수값 검증 실패 시 400 Status code를 반환한다. 
* 단일 선택 리스트, 다중 선택 리스트 후보를 0개 선택 시 400 Status code를 반환한다. 
* 단일 선택 리스트 후보를 2개 이상 선택할 시 400 Status code를 반환한다.


## **4. 설문조사 응답 조회 API**

**URL** `GET /surveys/{survey_id}/answers/{answer_id}?page_num={page_num}`


```
{
 "answers": [
   { "answer_id": "396960a5-d35a-4974-be12-654e77b825de"
    , "name": "설문명"
    , "description": "설문 설명"
    , "objects" : [
       {"type": "text", "id": "dg02k", "content": "단답형"}
      , {"type": "rich_text", "id": "4ggk3", "content": "장문형"}
      , {"type": "radio", "id": "3vjdp", "content": {"elements": [{"element_id": "2d8g2", "element_value": "요소 1", "selected": true}, ...]}},
      , {"type": "check_box", "id": "ehf20", "content": {"elements": [{"element_id": "fd3g2", "element_value": "요소 3", "selected": true}, 
      ...]
   }, ...]
}

```


**Response**

```
{
   "code": "200"
 , "message": "요청 성공"
}
```

* 성공 시 200 Status code(OK)을 반환한다.
* 해당 설문조사 ID가 없을 시 400 Status code를 반환한다. 
* 해당 설문조사 응답 ID가 없을 시 400 Status code를 반환한다. 
* page_num 값이 0이거나 존재하지 않는 값일 시 400 Status code를 반환한다. 


# Status codes


| **상태 코드**               | **반환 텍스트**                                              |
|------------------------------|------------------------------------------------------------|
| **200 OK**                   | 요청 성공                        |
| **400 Invalid Request**      | 파라미터 확인 필요        |
|                              | 유효성 검사 실패                      |
|                              | 필수값 부재                      |
| **404 Not Found**            | 요청 URL 부재       |
| **500 Server Error**         | 서버 에러 발생          |
| **503 Service Unavailable**  | 서버 일시적 오류 |



