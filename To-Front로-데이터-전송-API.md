### Request
- 0. 전체 데이터(GET):http://52.78.139.153:3000/categories/all
- 1. 한식 페이지(GET):http://52.78.139.153:3000/categories/0
- 3. 중식 페이지(GET):http://52.78.139.153:3000/categories/1
- 2. 일식 페이지(GET):http://52.78.139.153:3000/categories/2
- 4. 서양식 페이지(GET):http://52.78.139.153:3000/categories/3
- 5. 분식 페이지(GET):http://52.78.139.153:3000/categories/4
- 6. 전체 페이지(GET):http://52.78.139.153:3000/categories/100
### Response 200
[{
    "rank":"1",
     "id":"2",
    "name":"인하각",
    "currentTable":"3",
    "totalTable":"4",
    "remainTime":"5",
     "lat":"10",
      "lng":"15"
},
{
    "rank":"2",
    "id":"2",
    "name":"짜장면",
    "currentTable":"10",
    "totalTable":"20",
    "remainTime":"0",
    "lat":"127",
    "lng":"36"
},
{
    "rank":"3",
    "id":"3",
    "name":"kingdone",
    "currentTable":"8",
    "totalTable":"14",
    "remainTime":"0",
     "lat":"27",
    "lng":"136"
},
]