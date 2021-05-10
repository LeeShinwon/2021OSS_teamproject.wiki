## project 주제
<p>저희 팀의 project의 주제는 <b>베지테리언을 위한 음식 정보 알림이</b> 입니다.<br>
  음식 데이터들과 채식주의 범주를 다루어 베지테리언에게 유용한 음식 정보를 제공합니다.
</p>

## project가 가지고 있는 대략적인 기능 설명
<p>가장 기본적인 기능인 데이터를 Create, Read, Update, Delete하는 기능을 가지고 있습니다.<br>
  File I/O 기능이 있어 파일 데이터를 저장하고 업로드 할 수 있습니다.<br>
  이 mini project에는 분석하기 기능과 검색하기 기능이 있습니다. <br>
  분석하기 기능은 채식 음식의 칼로리와 선호도의 최대값, 최소값, 평균값을 알려줍니다.<br>
  검색하기 기능은 두가지입니다. <br>
  첫째로, 해당 음식의 베지테리언 허용범위를 검색할 수 있습니다. <br>
  둘째로, 추천받고 싶은 음식을 검색할 수 있습니다.
</p>

## 팀소개 및 팀원이 맡은 역할
<p>저희는 한동대학교 전산전자공학부 20학번 이신원, 20학번 정석민 학생입니다.<br>
  이신원 팀원은 메뉴함수 구현, 다중 데이터 처리를 도와주는 함수 구현, 검색하기 기능 구현을 맡았습니다.<br>
  정석민 팀원은 하나의 데이터를 CRUD 하는 함수 구현, File I/O 기능 구현, 분석하기 기능 구현을 맡았습니다.
 </p>

## 1. struct (담당자: 이신원, 5/5)
<br>Product라는 struct를 구축하였고, 그 멤버로는 name(char), level(int), type(int), calorie(int), like(int)가 있습니다.
<br>

## 2. CRUD 함수 (담당자: 정석민, 5/3~5/8)
* ### createProduct<br>

> 제품 추가 시 이용됩니다. <br>
<img width="589" alt="menu2" src="https://user-images.githubusercontent.com/82192923/117635481-ce69b680-b1ba-11eb-8dcc-1217331f5115.png">

* ### readProduct<br>

> 제품 조회 시 이용됩니다. <br>
<img width="357" alt="menu1" src="https://user-images.githubusercontent.com/82192923/117643777-bc404600-b1c3-11eb-98b6-e52a96376f85.png">
<br>

* ### updateProduct<br>

> 제품 수정 시 이용됩니다. <br>

<img width="505" alt="menu3" src="https://user-images.githubusercontent.com/82192923/117643784-be0a0980-b1c3-11eb-8896-7843749fcc06.png"><br>

* ### deleteProduct<br>

> 제품 삭제 시 이용됩니다.<br>

<img width="340" alt="menu4" src="https://user-images.githubusercontent.com/82192923/117643788-bf3b3680-b1c3-11eb-87e9-3e4a50ab820d.png">
<br>

## 3. 메뉴 함수 (담당자:이신원, 5/5)<br>

* ### selectMenu<br>
메뉴 리스트를 보여주고, 원하는 메뉴를 숫자로 입력받습니다. 그 값을 반환합니다.<br>
<img width="138" alt="스크린샷 2021-05-10 오후 6 28 21" src="https://user-images.githubusercontent.com/82192923/117638220-90ba5d00-b1bd-11eb-878a-47bff92dd820.png">
<br>
<br>

## 4. 다중 데이터 처리를 도와주는 함수 및 기타 (담당자: 이신원, 5/5~5/6)<br>
* ### 다중 데이터 처리를 도와주는 함수: listProduct<br>
> readProduct 함수가 하나의 데이터만 처리할 수 있도록 순차적으로 하나의 데이터를 parameter로 가진 readProduct 함수를 호출합니다.<br>
* ### 기타 함수: selectDataNo<br>
> updateProduct와 deleteProduct함수를 사용할 때, 어떤 데이터를 update or delete할지 선택할 수 있게 합니다.<br>
<br>

## 5. 검색하기 함수 (담당자: 이신원, 5/6~5/8)
* ### 제품 검색 1의 함수: searchLevel<br>
> 검색할 음식의 이름과 음식 종류에 대한 정보를 입력받고, 그 정보에 따라 검색한 음식이 어떤 유형의 베지테리언까지 먹을 수 있는지 검색해 주는 기능입니다.<br>

<img width="507" alt="menu7" src="https://user-images.githubusercontent.com/82192923/117640613-222ace80-b1c0-11eb-8ef4-52cd72b6b093.png">
<br>

* ### 제품 검색 2의 함수: recommendProduct<br>
> 검색자에게 허용 범위, 음식 종류, 100g당 최대 칼로리, 최소 추천수에 대한 정보를 입력 받고, 그 정보에 따라 프로그램이 가지고 있는 데이터 내에서 검색해 추천해주는 기능입니다.<br>

<img width="504" alt="menu8" src="https://user-images.githubusercontent.com/82192923/117640621-248d2880-b1c0-11eb-871a-08f3c25a95e4.png">
<br>

## 6. 분석하기 함수 (담당자: 정석민, 5/8~5/9)<p>
> 등록된 데이터를 탐색하여 가장 높은 칼로리를 가진 식품, 가장 적은 칼로리를 가진 식품, 식품들의 평균 칼로리가 무엇인지 알려줍니다. <br>
> 추가로 등록된 데이터를 탐색하여 가장 많은 추천을 받은 식품, 가장 적은 추천을 받은 식품, 식품들의 평균 추천 수가 무엇인지 알려줍니다. <br>

<img width="507" src="https://raw.githubusercontent.com/LeeShinwon/2021OSS_teamproject/main/screenshots/menu6.png">
</p>

## 7. File I/O 함수 (담당자: 정석민, 5/3~5/9)<p>
> txt 파일을 이용하여 파일의 데이터를 불러오고, 프로그램에서 적용된 데이터를 다시 txt 파일로 저장할 수 있게하는 기능입니다. <br>
> 실행 시 txt 파일의 데이터를 불러 온 후 데이터를 조회하는 화면 입니다. <br>
<img width="507" src="https://raw.githubusercontent.com/LeeShinwon/2021OSS_teamproject/main/screenshots/menu5_1.png"> <br>
> 파일 저장 메뉴를 통해 적용된 데이터를 txt 파일로 저장하는 화면입니다. <br>
<img width="507" src="https://raw.githubusercontent.com/LeeShinwon/2021OSS_teamproject/main/screenshots/menu5_2.png"> <br>
> 실제 product.txt 파일에 변화가 적용된 것을 확인한 캡쳐 화면입니다. <br>
<img width="507" src="https://raw.githubusercontent.com/LeeShinwon/2021OSS_teamproject/main/screenshots/menu5_3.png"> <br>

</p>