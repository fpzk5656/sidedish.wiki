# BE Sidedish

### 요구사항

1. 상품 카테고리별 목록 불러오기
2. 상품 세부 정보 불러오기
3. 주문 넣기

<br>

### HTTP API 설계

|http Method|URL| 역할 |
| -- | -- | -- |
| GET | /api/v1/products/{음식 카테고리}/{반찬 카테고리} | 상품 카테고리별 목록 불러오기 |
| GET | /api/v1/products/{상품id}/detail | 상품 세부 정보 불러오기 |
| POST | /api/v1/products/orders | 주문 넣기 |


<br>

| 음식 카테고리 | 요청 입력 값 |
| -- | -- |
| 든든한 메인요리 | 메인 |
| 정갈한 밑반찬 | 반찬 |
| 뜨끈한 국물요리 | 국물 |

<br>

| 반찬 카테고리 | 요청 입력 값 |
| -- | -- |
| 풍성한 고기 반찬 | 고기 |
| 우리 아이 영양 반찬 | 영양 |
| 맛있는 제철 요리 | 제철 |
| 편리한 반찬 세트 | 편리 |

<br>

### 데이터 테이블 설계

#### 상품 테이블
|역할|변수 이름|데이터 타입|
| -- | -- | -- |
|상품코드|code|Integer|
|상품 이름|name|varchar(30)|
|상품 수량|quantity|Integer|
|상세 정보|content|varchar(300)|
|가격|price|Integer|
|요리타입|dish_type|varchar(30)|
|반찬타입|side_dish_type|varchar(30)|
|적용중인 이벤트|apply_event|varchar(30)|
|이미지 경로|img_url|varchar(300)|
|배송 타입|delivery_type|Integer|

<br>

#### 기본 배송 정보 테이블
|역할|변수 이름|데이터 타입|
| -- | -- | -- |
|배송타입|delivery_type|Integer|
|배송비|delivery_charge|Integer|
|배송정보|delivery_info|varchar(30)|

<br>

### 요청 예시

#### `GET {퍼블릭 IP 주소}:8080/api/v1/products/{음식 카테고리}/{반찬 카테고리}`

```
/api/v1/products/메인

{
   "timestamp":"2022-04-27T06:04:26.489312",
   "statusCode":200,
   "statusName":"OK",
   "message":"성공",
   "data":[
      {
         "id":1,
         "name":"오리 주물럭_반조리",
         "content":"감칠맛 나는 매콤한 양념",
         "price":15800,
         "discountPrice":12640,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":2,
         "name":"잡채",
         "content":"탱글한 면발과 맛깔진 고명이 가득",
         "price":11610,
         "discountPrice":10449,
         "applyEvent":"이벤트특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/310_ZIP_P_0012_T.jpg"
      },
      {
         "id":3,
         "name":"소갈비찜",
         "content":"촉촉하게 밴 양념이 일품",
         "price":28900,
         "discountPrice":20230,
         "applyEvent":"런칭특가,이벤트특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":4,
         "name":"간장 코다리조림",
         "content":"쫀득한 코다리를 국내산 간장소스로 맛있게 조렸어요",
         "price":14900,
         "discountPrice":11920,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":5,
         "name":"꼬막비빔밥",
         "content":"매콤하게 입맛 돋우는",
         "price":7800,
         "discountPrice":5460,
         "applyEvent":"런칭특가,이벤트특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":6,
         "name":"궁중 떡볶이_반조리",
         "content":"영양 듬뿍 프리미엄 간장 떡볶이",
         "price":11800,
         "discountPrice":9440,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":7,
         "name":"초계국수_쿠킹박스",
         "content":"건강한 가정 간편식 여름 국수",
         "price":12800,
         "discountPrice":10240,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":8,
         "name":"쭈꾸미 한돈 제육볶음_반조림",
         "content":"쫄깃한 쭈꾸미와 고소한 돼지고기가 일품",
         "price":16900,
         "discountPrice":13520,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      }
   ]
}
```

```
/api/v1/products/반찬/영양

{
   "timestamp":"2022-04-27T06:06:50.308006",
   "statusCode":200,
   "statusName":"OK",
   "message":"성공",
   "data":[
      {
         "id":17,
         "name":"새콤달콤 오징어무침",
         "content":"국내산 오징어를 새콤달콤하게",
         "price":7500,
         "discountPrice":6000,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":18,
         "name":"호두 멸치볶음",
         "content":"잔멸치와 호두가 만나 짭쪼름하지만 고소하게!",
         "price":6800,
         "discountPrice":6120,
         "applyEvent":"이벤트특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      },
      {
         "id":22,
         "name":"두부조림",
         "content":"각종 영양이 가득 담긴",
         "price":7200,
         "discountPrice":5760,
         "applyEvent":"런칭특가",
         "imgUrl":"http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
      }
   ]
}

```

#### `GET {퍼블릭 IP 주소}:8080/api/v1/products/{상품id}/detail`

```
/api/v1/products/1/detail

{
    "timestamp": "2022-04-27T14:34:36.0912983",
    "statusCode": 200,
    "statusName": "OK",
    "message": "성공",
    "data": {
        "id": 1,
        "name": "오리 주물럭_반조리",
        "content": "감칠맛 나는 매콤한 양념",
        "price": 15800,
        "discountPrice": 12640,
        "quantity": 100,
        "dishType": "메인",
        "sideDishType": null,
        "applyEvent": "런칭특가",
        "imgUrl": [
            "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
        ],
        "deliveryType": 2,
        "shippingInfo": {
            "deliveryCharge": 2200,
            "deliveryInfo": "서울 경기 새벽 배송"
        }
    }
}
```

#### `POST {퍼블릭 IP 주소}:8080/api/v1/products/orders`

```
/api/v1/products/orders

// request (요청 JSON)
{
    "id": 1,
    "quantity": 20
}


// 위의 요청한 결과를 보려면 세부 정보 불러오기를 하면 된다.
/api/v1/products/1/detail

{
    "timestamp": "2022-04-27T16:21:03.1741133",
    "statusCode": 200,
    "statusName": "OK",
    "message": "성공",
    "data": {
        "id": 1,
        "name": "오리 주물럭_반조리",
        "content": "감칠맛 나는 매콤한 양념",
        "price": 15800,
        "discountPrice": 12640,
        "quantity": 80,                  // 원래 100 이었던 quantity 가 80 으로 바뀐 것을 볼 수 있다. 
        "dishType": "메인",
        "sideDishType": null,
        "applyEvent": "런칭특가",
        "imgUrl": [
            "http://public.codesquad.kr/jk/storeapp/data/main/1155_ZIP_P_0081_T.jpg"
        ],
        "deliveryType": 2,
        "shippingInfo": {
            "deliveryCharge": 2200,
            "deliveryInfo": "서울 경기 새벽 배송"
        }
    }
}


```
