## 📚 목차

- [현재 위치 감지하기](#현재-위치-감지하기)  
- [아이디값으로 이동하기](#아이디값으로-이동하기)  

## 현재 위치 감지하기
### 🦆 I WANT: 현재 페이지 배경화면과 대비되게 `currentNavItem`의 배경색이 변경됐으면 좋겠음
[🔗 참고자료1](https://mine-it-record.tistory.com/399)  
[🔗 참고자료2](https://developer.mozilla.org/ko/docs/Web/API/IntersectionObserver/IntersectionObserver)  
[🔗 참고자료3](https://heropy.blog/2019/10/27/intersection-observer/)  

### 결과물

<img src="https://github.com/KIMGEUNDU/Portfolio/assets/126174401/417e63e5-0281-455e-985b-535edcbb6377" width=400/>  
<br/>
<br/>

```
  const [bg, setBg] = useState('yellow');
  const [currentNavItem, setCurrentNavItem] = useState('IntroMenu');

 useEffect(() => {
    const observer = new IntersectionObserver(
      (e) => {
        e.forEach((v) => {
          if (🪴 v.isIntersecting) {
            setCurrentNavItem(v.target.id);

            🌲 switch (v.target.id) {
              case 'IntroMenu':
                setBg('yellow');
                break;

              case 'Promise':
                setBg('pink');
                break;
            }
          }
        });
      },
      🌴 { threshold: 0.2 }
    );

    const IntroPage = document.getElementById('IntroMenu');
    const PromisePage = document.getElementById('Promise');

    if (IntroPage && PromisePage) {
      🌱 observer.observe(IntroPage);
      🌱 observer.observe(PromisePage);
    }
  }, []);

const NavItem = styled.button<{ $current: boolean; $bg: string }>`
  background-color: ${(props) =>
    props.$current && props.$bg === 'yellow'
      ? props.theme.themeColor.brown
      : props.$current && props.$bg === 'pink'
      ? props.theme.themeColor.yellow
      : 'white'};
`;

```

* 🫘
  * `new IntersectionObserver`는 대상 요소를 비동기적으로 감지할 수 있는 수단을 제공

* 🌱
  * `observe()` 감시할 대상을 지정

* 🪴
  * `isIntersecting` 감시 대상이 루트 요소와 교차 상태로 들어왔는지 감지

* 🌲
  * 감지 대상의 id값이 무엇인지 찾고 배경색 state 변경해주기

* 🌴
  * `threshold` 감지 대상이 얼만큼 보일때 감지할지 결정
  * 가장 위로 올라갔을 때 감지하지를 못해서 넣어줌

## 아이디값으로 이동하기
### 🦆 I WANT: 해당 아이디값이 존재하는 위치로 스크롤이 이동했으면 좋겠음
[🔗 참고자료](https://www.youtube.com/watch?v=e4Afka5IOZ8&t=271s)

### 결과물
<img src="https://github.com/KIMGEUNDU/Portfolio/assets/126174401/9e1b3fa0-81cf-48f3-820c-fd2520957fba" width=800/>  
<br/>
<br/>

```
  function handleNavItemClick(id: string) {
    setCurrentNavItem(id);
    const element = document.getElementById(id);
    🫘 element?.scrollIntoView({ behavior: 'smooth' });
  }
 

 <NavItem
        id="navItem"
        $current={currentNavItem === 'IntroMenu'}
        $bg={bg}
        🌱 onClick={() => handleNavItemClick('IntroMenu')}
      >
        <NavItemTitle $current={currentNavItem === 'IntroMenu'}>
          Intro Menu
        </NavItemTitle>
      </NavItem>
      <NavItem
        id="navItem"
        $current={currentNavItem === 'Promise'}
        $bg={bg}
        🌱 onClick={() => handleNavItemClick('Promise')}
      >
        <NavItemTitle $current={currentNavItem === 'Promise'}>
          Promise
        </NavItemTitle>
      </NavItem>
```

* 🫘
  * `scrollIntoView()` 특정 element를 기준으로 스크롤을 이동시킨다

* 🌱
  * onClick 이벤트의 인수로 id 넘겨줌