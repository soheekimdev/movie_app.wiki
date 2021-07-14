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
    - [React and the Virtual DOM(virtual document object medel)](https://www.youtube.com/watch?v=BYbgopx44vo)
5. JSX는 react에서 나온 매우 custom한 유일한 개념
6. Component는 HTML을 반환하는 함수이다.
    - component를 작성할 때마다 `import React from 'react'` 써야 함~ 그렇지 않으면 React는 jsx가 있는 component를 사용하는 것을 이해하지 못함
    - component 이름은 대문자로 시작해야 함
    - 한 번에 하나의 component만 rendering할 수 있다. component 안에 또 component를 넣는 건 됨
7. JSX에서 이해해야 할 것: Component에 정보를 보낼 수 있다.
8. [#2.1 Reusable Components with JSX + Props](https://github.com/soheekimdev/movie_app/commit/8789e37fd4ba6199207447eb690ae1e6ccb25cb8)

    ```
    import React from 'react';

    ////아래 두 개는 결과가 똑같다.

    //첫 번째 방법
    function Fruit1(props) {
      return <h2>I like {props.fav}, {props.second}, and {props.third}.</h2>
    }

    function App1() {
      return (
        <div className="App">
          <h1>Hello</h1>
          <Fruit1 fav="strawberry" second="korean melon" third="banana" />
        </div>
      );
    }

    //두 번째 방법
    function Fruit2({ fav, second, third }) {
      return <h2>I like {fav}, {second}, and {third}.</h2>
    }

    function App2() {
      return (
        <div className="App">
          <h1>Hello</h1>
          <Fruit2 fav="strawberry" second="korean melon" third="banana" />
        </div>
      );
    }


    ////컴포넌트 재활용하기
    function Fruit3({ fav }) {
      return <h2>I like {fav}.</h2>
    }
    
    function App3() {
      return (
        <div className="App">
          <h1>Hello</h1>
          <Fruit3 fav="strawberry" />
          <Fruit3 fav="korean melon" />
          <Fruit3 fav="banana" />
        </div>
      );
    }
    
    
    export default App3;
    ```
9. [PropTypes와 함께 하는 타입 확인](https://ko.reactjs.org/docs/typechecking-with-proptypes.html)
10. setState를 호출할 떼미디 react는 새로운 state와 함께 render function을 호출한다. (중요)
11. [#3.2 Component Life Cycle](https://github.com/soheekimdev/movie_app/commit/e400d7c340d3450d816e9cd22eb65bbc3b063cdd)
    - [React.Component](https://ko.reactjs.org/docs/react-component.html)
    1. Mounting
        - constructor(): component가 mount될 때, component가 screen에 표시될 때, component가 나의 website에 갈 때, constructor를 호출함.
        - render(): 그 다음에! render().
        - componentDidMount(): component가 render되고 나면 componentDidMount의 순서가 온다,,, "이봐 이 component는 처음 render됐어" 이런 걸 알려줌..
    2. Updating
        - 내가 만든 기능들로 인해 페이지가 다시 렌더되는 것이 업데이트다~ 예를 들면 setState를 호출할 때~
        - render(): 업데이트 되면 한 번 더!
        - componentDidUpdate(): 예제에서 'add'또는 'minus' 버튼을 클릭하면 console창에 "render", "componentDidUpdate"가 띄워지는 걸 확인할 수 있다~
    3. Unmounting
        - component가 죽을 때(다른 페이지로 갈 때처럼)
        - componentWillUnmount()
12. JavaScript ES6 기능 활용 ([#3.3 Planning the Movie Component](https://github.com/soheekimdev/movie_app/commit/7e91c0e5d434966e3a70de0651994ac0bc275412))
    ```
    import React from 'react';

    class App extends React.Component {
      state = {
        isLoading: true
      };


    render() {
        return <div>{this.state.isLoading ? "Loading..." : "We are ready"}</div>;
      }

    //위와 아래는 결과가 같음

    render() {
        const { isLoading } = this.state;  //Get me isLoading from the state.
        return <div>{isLoading ? "Loading..." : "We are ready"}</div>;
      }


    export default App;
    ```
13. 하고 싶은 건: componentDidMount에서 data를 fetch. 그리고 API로부터 data fetching이 완료되면 "we are ready" 대신에 movie를 render하고 map을 만들고 다시 movie를 render하는 것.
14. 미래에 쓰고자 하는 state를 미리 선언하지 않아도 된다. (state 변수에 미리 나중에 추가될 array 같은 걸 빈 array로 만들어 놓는 등) 필수 아님. `this.setState({...})` ← 여기 `...`에 미리 정의하지 않은 새로운 state가 추가되어도 오류 안 난다.
15. `getMovies` function이 로드되는데 시간이 좀 필요하다고 JS에게 말해줘야 함. 기다리라고. → 이럴 때 async & await 사용
    - 앞에 `async`가 붙은 함수: 이 함수는 비동기야. 기다려.
    - 함수 내부에서 뭘 기다리길 원해? 앞에 `await`가 붙은 단계.
    - [#4.0 Fetching Movies from API]() 예제에서는 'getMovies' 함수를 실행할 때 기다려라, 언제까지? 'axios.get()'이 끝날 때까지.
16. async & awati는 같이 써야 함. 외부에 async, 내부에 await
17. `const { data: { data: { movies } } } = await axios.get("...");` 자꾸 헷갈리는 부분..
    ```
    const movies = await axios.get("...");
    console.log(movies.data.data.movies);
    ```
    위와 아래는 같음
    ```
    const { data: { data: { movies } } } = await axios.get("...");
    console.log(movies);
    ```
    `this.setState({ movies: movies });` 와 `this.setState({ movies });`도 같음.. 왜..?

    - 첫 번째 코드에서 `:` 앞의 `movies`는 state의 movies이고, 뒤의 `movies`는 axios의 movies(getMovies 함수 안에 있는 movies)임.. ([전체 코드 보기](https://github.com/soheekimdev/movie_app/commit/ffe31ce41907212fcc6d544c8b7b538e4b4d2624)) 그래도 아직 모르겠음..

    [구조 분해 할당](https://ko.javascript.info/destructuring-assignment)을 알아보자..
    
    좀 쉬고 와서 다시 보니까 알 것 같기도..
18. [React 실행오류 Cannot read property 'map' of undefined](https://devbirdfeet.tistory.com/47)
19. [#5.0 Deploying to Github Pages](https://github.com/soheekimdev/movie_app/commit/142ff1846dfc2f31537a3a0502a55965a88c7e1e)
    - `npm i gh-pages`: gh-pages는 내 웹사이트를 github의 github page 도메인에 나타나게 해준다.
        - 위 코드로 인스톨하고 package.json 파일에 다음 코드 추가: `"homepage": "https://soheekimdev.github.io/movie_app"` (모두 소문자여야 함)
        - package.json "scripts"에 다음 코드도 추가: `"deploy": "gh-pages -d build"`
    - gh-pages를 호출하고 build 폴더를 업로드한다.
    - 또 추가: `"predeploy": "npm run build"`
        - `npm run build`는 명령어.
        - 우리가 deploy를 호출할 때마다 npm은 알아서 predeploy를 먼저 호출할 것.
        - predeploy는 npm run build 할 것임.
        - build는 build script를 호출함.
        - 그리고 그 script는 나에게 folder를.. 줄 것..(?) 그럼 predeploy는 끝
    - predeploy가 끝나면 그 다음은 deploy...
        - deploy가 하는 일은 gh-pages를 호출하고 build folder를 업로드함(어디에..?)
    - 이제 터미널에 `npm run deploy` 입력!
        - build folder 생성된 것 확인할 수 있음.
    - 그리고 [https://soheekimdev.github.io/movie_app](https://soheekimdev.github.io/movie_app)로 이동하면!!!! 두둥 내가 만든 앱을 온라인에서 확인할 수 있음!!! 사람들이 github.io로 페이지 만든 거 이렇게 한 거군...
    - page title은 public/index.html에서 수정하면 댐.
        - 수정한 것은 바로 반영되지 않음. deploy를 다시 해야 함.
    - 요약
        1. gh-pages 설치: `npm i gh-pages`
        2. package.json에 homepage 추가: `"homepage": "username.github.io/projectname"` 소문자 사용 불가
        3. package.json에 명령어 2개 추가: `"deploy": "gh-pages -d build"`, `"predeploy": "npm run build"`
            - deploy: build folder를 업로드함. (build 폴더를 얻는 방법은 np run build를 실행시키는 것임)
            - predeploy: deploy를 호출하면 자동으로 실행됨. pre 뒤의 이름이 같아야 함.
        4. 끝! homepage url로 이동하면 확인 가능!
20. router는 url을 가져다가 확인하고 명령된 컴포넌트를 불러온다.
    - Route component의 중요한 props 두 개. rendering할 screen과 무엇을 할지
    - `<Route path="/about" component={About} />`: about.js로 들어가서 그 안의 내용을 보여줘
        - `/about`은 `{About}`과 이름이 같을 필요는 없다.
    - localhost url에서 맨 뒤에 `/about` path 추가하면 페이지 이동된다.
    - `/home` 과 `/home/introduction` 처럼 중첩된 path
        - home/introduction에서는 home과 introduction의 내용이 동시에 출력된다. 이것이 라우터가 작동하는 방식이기 때문.
        - 리액트가 해석하기에 home, /introduction 모두 match되기 때문에 둘 다 출력하는 것. 'home이 있네? 출력해야지~ introduction도 있네? 출력해야지~' => 두 개 다 출력됨.
        - Route component에 `exact={true}`를 추가하면 정확히 해당 path만 출력한다는 뜻.
21. [#6.2 Building the Navigation](https://github.com/soheekimdev/movie_app/commit/289adc9dd90df4bcffbe3829068c32d25095dccb)
    - Navigation component에 `<a href="/">Home</a>` 이런 식으로 적으면 페이지가 새로고침 된다. 왜냐하면 이건 html 문법이기 때문에 리액트는 죽고 새로고침.
    - 그래서 href 대신에 Link를 쓴다. Link는 이전에 설치한 패키지인 react-router-dom의 컴포넌트임.
    - `<Link to="/">Home</Link>` 이렇게 변경하면 더이상 페이지를 새로고침하지 않으면서 원하는 화면으로 이동할 수 있다.
    - 주의할 점은, Link는 Router 밖에서 쓸 수 없다. (예제에서는 `<HashRouter>...</HashRouter>` 안에서만 써야 한다는 뜻)
    - 모든 걸 라우터 안에서 써야 한다는 건 아니다. 예를 들면 footer는 `<HashRouter>...</HashRouter>` 밖에 있어도 된다. 하지만 Link를 쓴다면 그건 Router 안에 있어야 함.
    - BrowserRouter와 HashRouter는 기호에 따라 선택해서 사용. HashRouter는 path에 #가 추가됨. BrowserRouter는 github pages에 정확히 설정하기가 까다로움.
22. react-router-dom 패키지가 자동으로(내가 설정하지 않아도) 컴포넌트로 전송하는 props가 있음. history, location, match, staticContext. 그리고 이 props를 사용할 수 있음. ([#6.3 Sharing Props Between Routes - 1](https://github.com/soheekimdev/movie_app/commit/65a74aab6d4edcf1968fb9d44da8d9894d71d6a7), [#6.3 Sharing Props Between Routes - 2](https://github.com/soheekimdev/movie_app/commit/3b381b2a7d820bda9a591bcb4974779527d4d303))
23. [#6.4 Redirecting - 2](https://github.com/soheekimdev/movie_app/commit/da1ddfa262e3e768a27e1caaacbbfd96698b533f)
    - /home에서 카드 클릭 후 화면 넘어가면 해당 movie의 state가 /movie-detail 페이지로 전달되지만, 그냥 url에 /movie-detail을 쳐서 이동하면 state를 가져올 수 없다. 이걸 handling하기 위해 redirect 사용(url 변경으로 페이지 이동 시 자동으로 유저를 홈으로 데려감)
    - router가 기본으로 제공하는 history prop을 활용.
    - 이제 movie-detail로 가는 유일한 방법은 home에서 해당 카드를 클릭했을 때뿐임.
24. url path에 변수를 넣을 수도 있음. ([#6.4 Redirecting - 3](https://github.com/soheekimdev/movie_app/commit/eed256d7a780ac7d64b4cc55f31715274c8a1057))
25. 강의 끝!
