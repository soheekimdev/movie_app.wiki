1. Project Folder ↔ Repository 연동
    ```
    cd movie_app
    git init
    git remote add origin https://github.com/soheekimdev/movie_app
    git add .
    git commit -m "#1.0 Creating your first React App"
    git push origin master
    ```
2. 사용하지 않는 파일 및 코드 삭제 (강의는 2019년 버전이라서 조금 다름)
    - src/App.css
    - src/App.test.js
    - src/index.css
    - src/logo.svg
    - src/reportWebVitals.js
    - src/setuptests.js
    - src/App.js 코드 정리
    - src/Index.js 코드 정리
3. App.js의 div 안에 "Hello" 입력 → 띄워 놓은 브라우저(local host)에 바로 반영되는 것을 확인할 수 있음. create-react-app 의 어썸함~!
4. React가 동작하는 방식
    - public/index.html의 body 태그 안을 보면 `<div id="root"></div>` 이렇게 id가 root인 div 안이 비어있다. 그런데 브라우저 개발자 도구를 통해서 html 코드를 보면 `<div class="App">Hello</div>`가 추가되어 있다. '페이지 소스 보기'를 하면, 리액트로 작성한 내용은 어디에서도 찾을 수 없다. 빈 index.html만 보인다!
    - React는 내가 만든 application을 저 index.html div 사이에 넣는 역할을 한다~
    - src/index.js 의 `ReactDom.render ... document.getElementById('root') ...` 에서도 이 구조를 확인할 수 있다.
    - 이게 바로 React가 빠른 이유이다. React는 처음부터 내가 만든 App을 html에 넣지 않는다. 처음에는 빈 html을 불러오고 그 다음에 내가 만든 Application(컴포넌트)을 밀어넣는다. html을 유동적으로 추가하거나 제거한다.
5. 



