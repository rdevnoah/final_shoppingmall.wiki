## 1st week 2019.07.01~2019.07.05

#### 과제

1. 쇼핑몰 고객의 사용자 시나리오를 작성해주세요

   ㄴ 순서도와 같이 다이어그램으로 표시하여 주세요.

   Tip. 

   > 머리속에서 쇼핑몰에서 상품을 주문하고 확인한다고 생각하고 그 절차를 먼저 표현해보세요.
   >
   > 사용자 시나리오를 구성하며 실제 서비스에서 필요한 데이터와 숨겨진 데이터를 표현해보세요.

2. 쇼핑몰 데이터베이스를 설계하고 ERD와 테이블 및 각 컬럼의 정보를 작성해주세요.

   ㄴ 전체 테이블과 컬럼, 인덱스를 포함합니다.

   ㄴ ERD를 다이어그램으로 표시합니다.

   Tip.

   > 개인정보는 암호화 해야 합니다. DB 암보호화 함수를 고려해보세요.
   >
   > 확장과 성능을 고려해야합니다. 데이터 정규화에서 반드시 이를 고려해주세요.

#### 제출기한 및 방법

1. 제출기한

   > 목요일 자정전까지 1차제출
   >
   > 금요일 자정전까지 2차제출

2. 제출방법

   > github 위키에 자성하여 URL을 잔디를 통해서 전달해주세요.

3. 평가방법

   > 제출된 과제에 대해 주관적으로 평가합니다.
   >
   > ㄴ 평가된 결과는 차주 월요일날 상위 3명에 대해 공개합니다.



------

### Progress



#### ! Issue

- 비회원의 장바구니, 주문처리는 어떻게 할 것인가?
- 장바구니의 저장은 어떻게 할 것인가? (session, cookie, DB…etc)
- 상품의 옵션처리는 어떻게 할 것인가?
- 암호화 처리는 어떻게 할 것인가?



#### 1. 쇼핑몰 고객의 사용자 시나리오를 작성해주세요 - 순서도와 같이 다이어그램으로 표시하여 주세요.



![usecase](https://github.com/rdevnoah/final_shoppingmall/blob/master/images/usecase.png?raw=true)

### 필수 기능 및 Simple Scenario

##### 고객(회원, 비회원) 필수기능

- **회원가입** : 고객은 회원가입할 수 있다.
- **상품목록** : 고객은 상품목록을 확인할 수 있다.
- **상품주문** : 고객은 상품을 주문할 수 있다.
- **주문결제** : 고객은 주문한 상품을 결제할 수 있다.
- **장바구니** : 고객은 상품을 장바구니에 담을 수 있다.
- **주문내역** : 고객은 주문내역을 확인할 수 있다.

##### 관리자 필수 기능

- **상품관리** : 관리자는 상품을 등록하고 진열할 수 있다.
- **고객관리** : 관리자는 고객정보를 확인하고 관리한다.
- **주문관리** : 관리자는 주문정보를 확인하고 관리한다.
- **재고관리** : 관리자는 상품/진열관리를 통해 재고관리를 할 수 있다.

------

### Detail Scenario

<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품목록</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품 목록을 확인한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 상품 목록을 통해 상품을 쇼핑할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 메인 페이지의 상품 목록을 확인한다.<br>
2. 카테고리별로 상품 목록을 확인한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 사이트에 방문하여 메인페이지를 확인한다.<br>
1.2 관리자가 등록한 메인 상품들을 확인한다.<br>
1.3 판매량 순위별로 상품들을 확인한다.<br>
2.1 카테고리별로 상품들을 확인한다.<br>
2.2 각 카테고리별 상품들 또한 메뉴 이동 시 순위로 확인한다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>회원가입</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>비회원 사용자는 회원가입한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원 사용자는 쇼핑몰을 이용하기 위해 회원가입한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 쇼핑몰에 방문 후 회원가입한다.<br>
2. 주문 시에 회원가입 한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 쇼핑몰 방문 후 회원가입 버튼을 선택한다.<br>
1.2 필요정보들을 입력한 뒤 회원가입한다.<br>
2.1 비회원은 주문시에 회원가입할 수 있다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품검색</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품을 검색한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 상품을 상품명, 상품코드로 검색한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 상품명으로 검색한다.<br>
2. 상품코드로 검색한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1. 검색은 쇼핑몰 메뉴에 위치한다.<br>
2. 상품명, 상품코드 통합 검색된다. <br>
3. 검색결과는 상품목록과 같은 형태로 확인할 수 있다.<br>
4.1 검색결과가 포함된 카테고리들을 확인할 수 있다.<br>
4.2 원하는 카테고리별로 검색결과들을 확인할 수 있다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품 상세보기</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 원하는 상품을 상세보기한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원은 구매를 원하는 상품을 선택하여 상세보기 한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 상품들 중 자세히 보고싶은 상품을 상세보기 한다.<br>
2. 상세보기를 통해 구매, 장바구니, 위시리스트 세 가지를 선택할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 카테고리별로 아이쇼핑을 진행한다.<br>
1.2 자세히 보고 싶거나, 구매를 원하는 상품은 이미지를 클릭하여 상세보기를 할 수 있다.<br>
2.1 상세보기에서 상품의 자세한 정보를 확인하고, 관리자가 등록한 이미지, 사이즈 등을 확인한다.<br>
2.2 구매 , 장바구니의 경우 상품의 필수 선택 정보를 선택한 후 진행할 수 있다.<br>
2.3 위시리스트의 경우 필수 선택정보는 필요없다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>상품 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품을 주문한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 원하는 상품을 주문한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 회원은 상품 하나를 구매할 수 있다.<br>
2. 비회원은 상품 하나를 구매할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 원하는 상품을 상세보기한다.<br>
1.2 회원은 원하는 상품의 필수옵션을 선택한 뒤 주문버튼을 누른다.<br>
1.3 필수 사항 기입 후 주문 완료한다.<br>
2.1 비회원은 원하는 상품을 상세보기한다.<br>
2.2 비회원은 원하는 상품의 필수옵션을 선택한 뒤 주문버튼을 누른다.<br>
2.3 회원가입, 비회원 주문 중 비회원 주문을 선택한다.<br>
2.4 피수 사항 기입 후 주문 완료한다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>주문 결제</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 상품 or 상품들을 구매하여 결제할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>비회원은 주문한 상품을 결제할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 주문한 상품을 결제한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 주문과 결제는 함께 이뤄진다. </td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>장바구니, 위시리스트</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 원하는 상품을 장바구니, 위시리스트에 담을 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 원하는 상품을 한번에 주문, 혹은 추후에 주문하기 위해 장바구니, 위시리스트에 담는다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 장바구니에 담는다.<br>
2. 위시리스트에 담는다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 원하는 상품을 상세보기한다.<br>
1.2 고객은 원하는 상품을 필수 옵션까지 선택한 뒤 장바구니에 담는다.<br>
2.1 고객은 원하는 상품을 상세보기한다.<br>
2.2 고객은 원하는 상품을 위시리스트에 담는다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>장바구니 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 장바구니에 담긴 상품들을 주문할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 장바구니 전체 혹은 일부분만 선택하여 구매할 수 있다.<br>
2. 고객은 장바구니에 담긴 상품의 옵션을 변경할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 장바구니로 이동한다.<br>
1.2 장바구니에 담긴 상품중 원하는 상품을 선택하고 주문한다.<br>
1.3 장바구니에 담긴 상품 전체를 주문한다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 위시리스트 주문</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 위시리스트에 담긴 상품을 주문한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 위시리스트의 상품들을 장바구니로 옮기거나 바로 주문한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 고객은 위시리스트의 상품들을 장바구니로 옮긴다.<br>
2. 고객은 위시리스트의 상품들을 바로 구매한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 고객은 위시리스트 상품들 중 장바구니로 옮길 상품들의 옵션을 선택한다.<br>
1.2 옵션이 선택된 상품들을 장바구니로 옮긴다.<br>
2.1 고객은 위시리스트 상품들 중 주문할 상품들의 옵션을 선택한다.<br>
2.2 옵션이 선택된 상품들을 주문한다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 주문내역1</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>고객은 주문내역을 확인한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원, 비회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>고객은 마이페이지의 메뉴를 통해 주문내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 회원이 주문내역을 확인한다.<br>
2. 비회원이 주문내역을 확인한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 로그인한다.
1.2 마이페이지를 선택한 뒤 주문내역 메뉴를 선택한다.<br>
1.3 주문내역을 확인한다.<br>
2.1 비회원은 마이페이지를 선택한 뒤 주문내역 메뉴를 선택한다.<br>
2.2 비회원은 주문내역을 확인흔다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 주문내역2</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>회원은 마이페이지에서 주문 내역을 확인할 수 있다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원은 주문 내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 회원은 주문내역을 확인할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 마이페이지에서 주문 내역을 확인할 수 있다.<br>
1.2 주문내역은 기간별로 확인할 수 있다.<br>
1.3 주문내역은 취소/반품/교환 내역으로 확인할 수 있다.<br>
1.4 주문상품의 상세보기를 할 수 있다.</td>
  </tr>
</table>





<table>
  <tr>
  	<td style="font-weight : bold;">Usecase name</td>
    <td>마이페이지 - 회원정보수정</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Usecase description</td>
    <td>회원은 회원정보를 수정한다.</td>
  </tr>
  <tr>
  	<td style="font-weight : bold;">Primary Actor</td>
    <td>회원</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Goal</td>
    <td>회원은 회원정보를 수정할 수 있다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Basic Flow</td>
    <td>1. 마이페이지에서 회원정보를 수정한다.</td>
  </tr>
    <tr>
  	<td style="font-weight : bold;">Extended Flow</td>
    <td>1.1 회원은 로그인한다.<br>
1.2 마이페이지를 선택한 뒤 회원정보 메뉴를 선택한다.<br>
1.3 수정할 수 있는 회원정보를 수정기입한다.<br>
1.4 수정을 완료하기 위해 비밀번호를 입력한다.</td>
  </tr>
</table>