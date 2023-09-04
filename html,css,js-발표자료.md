- 참고사항
    
    만약 추가적인 설명이 필요하다면 알려주세요(css 마진같은 부분) 따로 강좌를 만들도록 하겠습니다
    

> visual studio code를 열어서 새로운 폴더를 하나 만들어주세요!!
> 
- 폴더구조
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/df9a2486-6472-49d6-ae3a-f4fb5039deaf/Untitled.png)
    

# 1. html

## step 1. block element와 inline element

먼저 블럭 요소와 인라인 요소에 대해서 먼저 알아보겠습니다.

기본셋은 이걸 참고하세요

- 기본셋
    
    ```html
    <!DOCTYPE html>
    <html lang="kr">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>로그인페이지</title>
    </head>
    <body>
    
    </body>
    </html>
    ```
    

> vsc를 켜서 하나씩 따라서 타이핑 해보고 라이브 서버를 통해서 결과를 확인해보세요
> 

### 블럭요소

블럭요소는 말 그대로 블럭처럼 쌓이는 요소들 입니다 html 태그의 대부분이 이렇게 만들어져 있습니다. java로 따지면 스택을 생각하면 됩니다.

한번 블럭 요소들을 만져봅시다!!

가장 기초적인 h1태그를 만들어봅시다

```html
<h1>로그인</h1>
```

다음 form과 input태그를 사용하여 뭔가 적을 수 있는 칸을 하나 만들어봅시다

```html
<h1>로그인</h1>
<form>
   <input type="text" placeholder="아이디">
</form>
```

그 다음 form 태그 밑에다가 div 태그를 사용하여 아무 글자나 적어봅시다

```html
<body>
  <h1>로그인</h1>
  <form>
    <input type="text" placeholder="아이디">
  </form>
  <div>소리에게돈!</div>
</body>
```

눈치를 채셨나요? 모든 요소들이 블럭 처럼 쌓이고 있습니다. 우리는 이걸 block element라고 합니다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/65779edd-7f58-480d-b3ad-1b03eb851b69/Untitled.png)

### 인라인 요소

자 그러면 div태그를 지우고 비밀번호 넣는 input 태그를 와 로그인 버튼까지 만들어봅시다!!

```html
<body>
  <h1>로그인</h1>
  <form>
    <input type="text" placeholder="아이디">
    <input type="text" placeholder="비밀번호">
    <input type="submit" value="로그인">
  </form>
</body>
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/0be9fe3e-c9ba-497e-9ef3-6e358db38c5d/Untitled.png)

어라, 아까는 블럭처럼 쌓이던 요소들이 가로로 길게 늘어집니다.

이것이 바로 인라인 요소입니다. java에선 queue를 생각하면 좋겠네요! 쉽게 말하자면 글자처럼 가로로 적히는 요소들입니다 input 외에도 span, image 태그들이 있습니다

<aside>
💡 외울필요는 없습니다!
태그를 적어보고 가로로 적히면 인라인 요소구나를 파악하여 수정을 진행하면 됩니다.
수정하는 부분은 div로 감싸기, flex 엘리먼트로 만들기 등등 많은 경우의 수가 있으니 구글링하여 참고하시면 됩니다.

</aside>

---

# 2. CSS

## step 1. 연결

<aside>
💡 이 단계는 필수가 아닙니다.
예쁜게 좋다고 생각하시면 가볍게 따라하셔도 좋고 본인이랑 안맞다고 생각하시면 건너 뛰시거나 맨 아래 코드를 복사 붙여넣기 하셔도 좋습니다

</aside>

먼저 css 파일을 만들어주세요!! (위의 폴더구조 확인)

물론 html 자체에 style 태그로 css 효과를 줄 수도 있지만 프론트 개발자에게  코드를 받을 수도 있다는 걸 감안하고 제대로 링크를 걸어서 스타일링 해봅시다

<head> 태그 위에 아래처럼 코드를 작성해주세요

```html
<link rel="stylesheet" href="css파일 경로" />
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>로그인페이지</title>
  <link rel="stylesheet" href="RunningMate.css" />
</head>
<body>
  <h1>로그인</h1>
  <form>
    <input type="text" placeholder="아이디">
    <input type="text" placeholder="비밀번호">
    <input type="submit" value="로그인">
  </form>
</body>
</html>
```

위의 폴더 구조를 보시면 다른 폴더없이 만들었기 때문에 경로가 간단하지만 만약 폴더를 만들었다면 

css/runningMate.css이런 식으로 파일 주소를 적어주시면 됩니다. 

그럼 이제 스타일이 잘 들어가는지 확인을 해봅시다

```css
h1 {
  color: red;
}
```

css 파일에 이렇게 적어봅시다

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/7aa9981a-2ec7-4d95-baea-08c30c226d42/Untitled.png)

이렇게 제목이 빨갛게 변했다면 css파일 연결이 잘 된것입니다.

여기까지 완료했다면 한번 예쁘게 꾸며볼까요?

<aside>
💡 어차피 디자인은 디자이너들이 해줄테니 우리는 디자인까지 신경쓸 필요는 없습니다!! css가 어떻게 굴러가는지 확인을 해봅시다

</aside>

## step 2. id 와 class

css에는 id와 class가 있습니다. 만약 이 두개의 차이점이 궁금하시다면 

[[클래스(class)와 아이디(id)의 차이점](https://heinafantasy.com/155)](https://heinafantasy.com/155)

여기 링크를 참고해보세요!

만약 얀궁금하시면 그냥 아래의 코드를 붙여넣기 하시면 됩니다! 간단하게 말하자면 id는 페이지당 하나의 태그에만 줄 수 있지만 class는 여러개에 줄 수 있어서 input태그 같이 중복된 스타일일 경우에 유용하게 쓰일 수 있습니다!!

```css
 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>로그인페이지</title>
  <link rel="stylesheet" href="RunningMate.css" />
</head>
<body>
  <h1 id="title">로그인</h1>
  <div class="login_form">
    <form>
      <input type="text" name="email" class="input_field" placeholder="아이디">
      <input type="text" name="password" class="input_field" placeholder="비밀번호">
      <input type="submit" value="로그인" class="submit_btn">
    </form>
  </div>
</body>
</html>
```

복붙 하세요!!

## step 3. 꾸미기

먼저 브라우저에 기본으로 적용된 마진값을 없애기 위해서 body에 margin 0 값을 주도록 하겠습니다! 여기서 body는 브라우저 전체 화면을 뜻합니다.

또한 css 이니셜라이징을 위한 코드를 추가해봤습니다

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}
```

다음 제목을 중앙으로 넘겨봅시다

```css
#title {
  text-align: center; // text를 정렬하는 속성
}
```

form 태그를 감싸고 있는 div태그를 움직여 로그인 폼을 중앙으로 밀어봅시다

```css
.login_form {
  background-color: #eeeef1; // 배경색
  border: 0; // 테두리 굵기를 0으로
  width: 300px; : 폭을 조정
  border-radius: 5px; // 테두리를 둥글게
  padding: 20px; // 테두리 안쪽 여백을 조정
  margin: 0 auto; // 위,아래는 0px로 좌우는 auto로 주어서 중앙으로 미는 기법
}
```

그 다음 input두개를 동시에 조정해봅시다

```css
.input_field {
  font-size: 14px; // 글자 크기 조정
  margin-bottom: 10px;// 테두리 바깥 여백의 밑부분 여백 조정
  border: none; // 테두리 삭제
  border-radius: 5px; // 테두리 둥글게
  padding: 10px; // 테두리 안쪽 여백을 조정
	width: 100%; // 폭조정(100%로 지정하면 부모크기를 넘지않는 한에서 최대로 커짐)
}
```

버튼도 조정해봅시다!

```css
.submit_btn {
  color: #eeeef1;
  font-size: 14px;
  background-color: #1bbc9b;
  margin-bottom: 30px;
  padding: 10px;
  border: none;
  border-radius: 5px;
  width: 100%;
}
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/0ae4e8e5-d320-49b5-a790-2399a6ea9fdd/Untitled.png)

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background-color: #1bbc9b;
}

#title {
  text-align: center;
}

.login_form {
  background-color: #eeeef1;
  border: 0;
  width: 300px;
  border-radius: 5px;
  padding: 20px;
  margin: 0 auto;
}

.input_field {
  font-size: 14px;
  margin-bottom: 10px;
  border: none;
  border-radius: 5px;
  padding: 10px;
  width: 100%;
}

.submit_btn {
  color: #eeeef1;
  font-size: 14px;
  background-color: #1bbc9b;
  margin-bottom: 30px;
  padding: 10px;
  border: none;
  border-radius: 5px;
  width: 100%;
}
```

---

# 3. javascript로 돔 제어해보기

쉬운 이해를 위해 아래와 같이 id값을 주었습니다

- 코드
    
    ```jsx
    **<!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>로그인페이지</title>
      <link rel="stylesheet" href="RunningMate.css" />
      <script src="RunningMate.js" defer></script>
    </head>
    <body>
      <h1 id="title">로그인</h1>
      <div class="login_form">
        <form>
          <input type="text" name="id" id="id_input" class="input_field" placeholder="아이디">
          <input type="text" name="password" class="input_field pw_input" placeholder="비밀번호">
          <input type="submit" value="로그인" id="login_btn" class="submit_btn">
        </form>
      </div>
    </body>
    </html>**
    ```
    

## step 1. 파일 연결하기

javascript의 DOM은 객체로 이루어져 있습니다. 즉, 화면 전체는 document라는 클래스이고 그 안의 요소들을 사용한다고 생각하시면 됩니다

먼저, 자바스크립트 파일을 만들어봅시다 확장자는 js입니다 맨 위에 파일구조를 확인하세요!

다 만들었다면 js파일을 추가해볼겁니다

```css
<script src="RunningMate.js" defer></script>
```

이 코드를 html의 css파일을 추가한 바로 밑에 넣어주세요! defer를 꼭 넣어주셔야 합니다 그렇지 않으면 html을 script가 기다려주지 않아서 돔을 제어할 수 없습니다.

## step 2. 돔 요소 가져오기

이제 돔 요소를 하나씩 가져와봅시다.

우리가 이벤트를 걸 돔 요소는 어떤걸까요? 

아이디 input, 비밀번호 input, 로그인 버튼일겁니다. 

비밀번호를 제어하는 부분은 아이디와 똑같으니 생략하고 아이디 input부터 가져와 보도록 하겠습니다.

### id input 가져오기

우리는 h1태그를 제외한 모든 태그들에게 class라는 별명을 주었습니다. js에는 document.getElementByClassName()이라는 돔 요소중 class를 사용해 별명을 붙힌 아이들을 가져오는 함수가 있습니다.

```jsx
const idInput = document.getElementById("id_input");
```

함수를 사용해서 idInput이라는 태그에 요소를 할당하였습니다. 한번 콘솔에 찍어봅시다 라이브서버에서 콘솔창을 키고..

```jsx
const idInput = document.getElementById("id_input");
console.log(idInput);
```

이렇게 코드를 작성 후 콘솔창을 보면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/068dc741-7623-4533-996b-deb23bc73493/Untitled.png)

돔이 잘 잡혀있는 것을 볼 수 있습니다.

### button 가져오기

버튼도 한번 잡아볼까요

```jsx
const idInput = document.getElementById("id_input");
console.log(idInput);
const loginBtn = document.getElementById("login_btn");
console.log(loginBtn);
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/70f2a494-3ef7-47d6-be23-38335491702c/Untitled.png)

역시 잘 잡힌것을 확인할 수 있습니다.

## step 3. 이벤트 걸어보기

### id에 이벤트 걸어보기

id를 치는 input에 이벤트를 걸어봅시다 제가 할 것은 아이디를 적는 input에 무언가를 적으면 그것을 콘솔창에 출력하고 싶습니다.

먼저 원하는 함수를 호출해줍니다

우리는 미리 잡아놓은 idInput이라는 돔요소에 이벤트를 걸고싶기 때문에

```jsx
idInput.addEventListener("input", getInputValue);
```

idInput에 이벤트를 걸껀데 잘들어~~(addEventListener) input이라는 이벤트를 걸꺼고 getInputValue라는 함수를 사용할거야~~ 라고 컴퓨터에게 코드로 알려줍니다

그럼 우리가 할 것은 함수를 만드는 작업이겠죠 만들어봅시다

```jsx
function getInputValue() {
  const inputValue = document.getElementById("id_input").value;
  console.log(inputValue);
  return inputValue;
}
```

원하는 돔 객체의 value값을 input에 담아주고 그걸 리턴해줍니다. 그 전에 콘솔로 한번 찍어서 보여주도록 하면..

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/54eda706-2c8b-411e-af0b-e8c1de12c6fc/Untitled.png)

내가 input에 적는 내용들이 콘솔에 잘 들어가게 됩니다!! 이로써 우리는 inputValue에 내가 적은 내용들이 들어간다는 것을 알게 되었습니다.

똑같은 방법으로 버튼에도 이벤트를 걸 수 있습니다.

```jsx
const idInput = document.getElementById("id_input");
const loginBtn = document.getElementById("login_btn");

function getInputValue() {
  const inputValue = document.getElementById("id_input").value;
  return inputValue;
}

idInput.addEventListener("input", getInputValue);
```

여기까지 코드를 정리해주겠습니다

### 버튼에 이벤트 걸어보기

```jsx
function onSubmitListener() {
  alert("로그인에 성공 하였습니다!");
}

loginBtn.addEventListener("click", onSubmitListener);
```

버튼에는 간단한 이벤트만 걸어보도록 합시다 클릭하면 경고창에 로그인에 성공하였습니다 라는 문구가 뜨면 성공입니다

감이 좀 잡히셨나요? 그럼 비밀번호 input을 혼자서 제어해봅시다

- 전체 코드
    
    ```jsx
    const idInput = document.getElementById("id_input");
    const loginBtn = document.getElementById("login_btn");
    
    // input이벤트
    function getInputValue() {
      const inputValue = document.getElementById("id_input").value;
      return inputValue;
    }
    
    idInput.addEventListener("input", getInputValue);
    
    // 버튼 이벤트
    function onSubmitListener() {
      alert("로그인에 성공 하였습니다!");
    }
    
    loginBtn.addEventListener("click", onSubmitListener);
    ```
    

# 4. javascript 간단한 validation

- 코드
    
    ```jsx
    const idInput = document.getElementById("id_input");
    const loginBtn = document.getElementById("login_btn");
    
    // input이벤트
    function getInputValue() {
      const inputValue = idInput.value;
      return inputValue;
    }
    
    idInput.addEventListener("input", getInputValue);
    
    // 버튼 이벤트
    function onSubmitListener() {
      alert("로그인 완료")
    }
    
    loginBtn.addEventListener("click", onSubmitListener);
    ```
    

> 코드를 살짝 수정하였습니다!!
> 

홈페이지 회원가입을 하면 회색 글씨로 비밀번호는 8자리이상, 대문자포함, 특수문자포함 이런 글씨들을 보신적이 있으신가요? 그런것들이 전부 validation check입니다. 제대로 입력하지 않으면 빨간불이 들어오거나 하는 것들은 프론트에게 맡기고 우리는 validation을 어떤식으로 짜는지 확인만 해보기로 합시다

## 1. required

html에 required속성을 주는 방법입니다.이 속성을 준 태그는 필수로 작성해야 하고 브라우저에서 자체적으로 오류 메세지를 띄웁니다

## 2. :invaild :vaild

다음은 css속성으로 주는 방법입니다. 보통은 border 색상을 바꿔 표시합니다 하지만 이 방법의 단점은 작성하기도 전에 효과가 적용 된다는 것..

## 3. javascript로 유효성 체크 하는법

우리는 이 방법을 배워봅시다

### 유효성 체크해보기

아까 자바스크립트 코드에서 버튼 부분을 확인하면 현재는 빈칸이어도 성공했다는 메세지가 출력되도록 만들어 놓았습니다.

우리는 우선 빈칸일 때 로그인이 불가하도록 만들고 싶습니다. 해봅시다

```jsx
function onSubmitListener() {
  if (getInputValue() === "") {
    alert("아이디를 작성해주세요");
  } else {
    alert("로그인이 완료되었습니다.");
  }
}
```

아까 이벤트 함수에 조건을 주었습니다 getInputValue라는 우리가 만든 함수도 사용을 해봤습니다

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ad02f7bd-0272-4abf-a80c-12f780d956df/22570afa-eff3-4840-adb9-a16149821bf4/Untitled.png)

아이디를 적지 않았더니 이런 문구가 떳습니다. 이것이 validation의 기초입니다!!

## 추가 : 정규식을 이용한 validation

회원가입시 아이디, 이메일 이름 등등을 정규식을 활용하여 체킹할 수 있는데 종류같은 경우는 구글링하면 다 나옵니다 하지만 우리는 어떻게 사용하는지 알아야할 필요가 있습니다

우선 원하는 정규식을 변수에 할당합니다

```jsx
const regEmail = /^[A-Za-z0-9_\.\-]+@[A-Za-z0-9\-]+\.[A-Za-z0-9\-]+/;
```

이것은 이메일 검사를 하는 정규식 입니다

그 다음 원하는 조건을 만듭니다

```jsx
// 버튼 이벤트
function onSubmitListener() {
  if (getInputValue() === "" || getInputValue() === null) {
    alert("아이디를 작성해주세요");
  } else if (regEmail.test(getInputValue()) == false) {
    alert("정확한 이메일을 입력해주세요");
  } else {
    alert("로그인이 완료되었습니다.");
  }
}
```

정규식을 할당한 변수에는 test()라는 함수가 있습니다. 이것은 정규식을 검사하여 같으면 true 다르면 false를 반환합니다.

이걸 사용하여 우리는 체킹을 할 수 있습니다 validation을 이런식으로 조건문을 활용하여 하나씩 늘려가는 것이 정석입니다.

<aside>
💡 validaition은 매우 복잡합니다!! 유효성 검사의 강도라는것이 있습니다. 내가 얼마나 강하게 조건을 걸건지 결정하는 부분인데 이 부분이 정말 방대합니다. 그때 그때 구글링을 통하여 최신 validation을 확인하여 적용시킵시다!!

</aside>

-끝-