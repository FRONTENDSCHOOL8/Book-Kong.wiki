### Coding Convention


***


**HTML**

- 웹 접근성 및 표준 준수: Web Developer
- SSG로 서버 호스팅 후 ‘Web Developer’ extension의 HTML validation 기능 사용

**CSS**

- CSS를 위한 className 작성 시 BEM(Block Element Modifier) 패턴 사용 : (재사용 가능한 컴포넌트 이름 - block)__(block 내 element 이름 - element)--(block이나 element의 속성 - modifier)
- Reference: https://nykim.work/15
- CSS 작성 시 color, text, effect, padding 값 등은 모두 시안에서 뽑은 변수 명을 이용하여 작성

**JS**

- **변수 관련 사항**
    - 변수 명은 변수의 의미를 파악할 수 있도록 작성
    - 변수 명은 camelCase로 작성
    - let은 동적인 변수를 선언할 때에만 사용하기.
- **Component 관련 사항**
    - Component 이름은 PascalCase로 작성
    - Component는 함수 선언문으로 선언( ex) function BookKong( ) { } )
    - export default는 맨 아랫줄에 작성
- **함수 관련 사항**
    - 함수 이름은 항상 동사로 시작하기.
      - 예시
        - show: 뭔가를 보여주는 함수일 경우
        - get: 값을 반환하는 함수일 경우
        - calc: 무언가를 계산하는 함수일 경우
        - create: 무언가를 생성하는 함수일 경우
        - check: 무언가를 확인하고 boolean 값을 반환하는 함수일 경우
        - cf) 함수 이름 짓기와 관련된 자바스크립트 인포 문서 내용(https://ko.javascript.info/function-basics)        
            - 함수는 어떤 `동작`을 수행하기 위한 코드를 모아 놓은 것입니다. 따라서 함수의 이름은 대개 동사입니다. 함수 이름은 가능한 한 간결하고 명확해야 합니다. 함수가 어떤 동작을 하는지 설명할 수 있어야 하죠. 코드를 읽는 사람은 함수 이름만 보고도 함수가 어떤 기능을 하는지 힌트를 얻을 수 있어야 합니다.
            - 함수가 어떤 동작을 하는지 축약해서 설명해 주는 동사를 접두어로 붙여 함수 이름을 만드는 게 관습입니다. 다만, 팀 내에서 그 뜻이 반드시 합의된 접두어만 사용해야 합니다.
  - 하나의 함수는 하나의 동작만 담당하도록 함수 작성하기.
  - Event handler 함수 명 작성 시 가급적이면 앞에 handle 붙여주기.
  - 함수명은 함수의 의미를 파악할 수 있도록 작성
  - Prettier를 사용하여 formatting 후 커밋
  - ESLint를 사용하여 에러 linting 후 커밋
  - ESLint가 알려주는 에러 임의로 제거하지 말 것
  - 문(statement)의 depth 2 이상으로 넘기지 않기.


**이미지 및 경로**
- 아이콘: svg 포맷 / 이미지 : png 포맷
- 경로: 상대 경로 사용
- 이미지 import 시

**시안**
- 모바일 safe-area: 16px
- 거의 다 간격은 16px로 맞췄고, 자세한 사이즈는 figma 시안의 내용 더블 클릭해서 확인하기.

**상태 관리**
- Theme 값은 Local storage에서 관리하기.
