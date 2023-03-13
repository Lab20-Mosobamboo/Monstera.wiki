📌 Naming Convention
---
✅


**1. prettier 사용 ○ <br/>**<br/>
**2. 들여쓰기 2개<br/>** <br/>
**3. 클래스명은 카멜케이스 또는 BEM 방식 사용<br/>**<br/>
**4. **reset.css 로 css 초기화** 후 스타일링 합니다.<br/>**<br/>
**5. 함수형 컴포넌트 사용<br/>**<br/>

**6. components 이름은 Pascal case로 작성한다.** <br/>
 
> *pascal case : 첫 단어를 대문자로 시작하는 표기법* 
```
Header.js Footer.jsx MainBanner.js BlogList.jsx
```
<br/>

**7. Non-components 이름은 Camel case로 작성한다**. <br/>

> *Camel case : 띄어쓰기 대신 대문자로 단어를 구분하는 표기 방식* )
```
myUtilityFile.js cookieHelper.js fetchApi.js
```
<br/>

**8. Unit test 파일명은 대상 파일명과 동일하게 작성해라**. <br/>
```
MainBanner.js MainBanner.test.js BlogList.js BlogList.test.js
```
<br/>

**9. 속성명은 Camel case로 작성해라.**. <br/>
```
className
<div className=""></div>

onClick, onSubmit
<div onClick="{}" onSubmit="{}"></div>
```
<br/>

**10. inline 스타일은 Camel case로 작성해라.**. <br/>
```
<div style={{ fontSize: '1rem', fontWeight: '700' }}></div>
```
***

📌 BUG AVOIDANCE
---


**1. null 또는 undefined일 수 있는 값은 optional chaining 연산자 (?.)를 사용한다.**

```
obj?.prop;
obj?.[expr];
arr?.[index];
func?.(args);
```

**2. side-effects를 피하기 위해 외부 데이터를 props로 받아서 사용한다.**

**3. console.log()를 모두 지운다.**

**4. props는 읽기 전용으로 사용하며, 직접 수정하지 않는다.**

<br/><br/>

📌 ARCHITECTURE & CLEAN CODE
---

**1. 유틸리티 파일을 만들어 중복된 코드를 피한다.**

**2. Presentational 컴포넌트와 Container 컴포넌트를 분리하여 사용한다. [Container 컴포넌트와 Presentational 컴포넌트](https://jeffgukang.github.io/react-native-tutorial/docs/state-tutorial/redux-tutorial/04-container-and-presentational/container-and-presentational-kr.html)**

**3. 고차 컴포넌트(Higher Order Components, HOC)는 적절하게 사용한다.**

**4. JS, test, css로 파일을 분리한다.**

**5. 반복되어 import되는 이름을 줄이기 위해 각 폴더에 index.js 파일을 만든다.**


<br/><br/>

📌 ES6
---
**1. spread 연산자를 사용한다.**

**2. 구조 분해 할당을 사용한다.**

**3. let과 const만 사용한다. (var 사용금지, 되도록 const 권장)**

**4. 되도록 화살표 함수를 사용한다.**

**5. 직접 null을 체크하기 보다 optional chaining 연산자 (?.)를 사용한다.**

<br/><br/>

📌 TESTING
---

**1. 테스트를 작성한다.**

**2. 적정 수준의 테스트 커버리지를 유지한다.**

**3. 하나의 테스트 파일에서 하나만 테스트 한다.**

**4. 테스트 코드안에서 로직을 사용하지 않는다.**

**5. 테스트 클래슽는 하나의 클래스만 테스트 한다.**

**6. 네트워크, 데이터 베이스와 직접 통신하지말고 가짜 함수를 사용한다.**

<br/><br/>

📌 CSS
---

**1. inline css를 사용하지 않는다.**

**2. 명명 규칙을 지킨다. (네이밍 컨벤션 - bem, SUIT 등)**

<br/><br/>

📌 Comment
---

```
**// 기본 주석**

**// ?** 의견을 묻는 주석 예시입니다.
 → 의견을 구해야하거나, 피드백을 구하려할때 사용해주세요

**// !** 주의해주세요
→ 신경쓸 부분이나 중요한 이야기가 있을 때 사용해주세요

**// todo** A부분 로직 완성하기. 여기까지 진행
→ 개인적으로 북마크처럼 이용하시면 용이해서 추가해봤습니다. push때에는 지워주세요.

주석을 최대한 안쓰게끔 코드를 작성해주세요!
```

분류가 될만한 부분은 줄 주석으로 나눠주세요. (하단 확장을 설치해주세요)

[[Comment Divider - Visual Studio Marketplace]](https://marketplace.visualstudio.com/items?itemName=stackbreak.comment-divider)

![image](https://user-images.githubusercontent.com/108967196/224225290-941c2b3c-ce0a-4b32-b800-9dca4b2806c9.png)


