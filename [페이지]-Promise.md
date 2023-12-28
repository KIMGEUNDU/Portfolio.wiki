## 📚 목차

- [Window 스크롤이벤트](#Window-스크롤이벤트)  
- [가제 2](#가제-2)  
- [가제 3](#가제-3)  

## Window 스크롤이벤트
### 🦆 I WANT: 스크롤 한번에 한 페이지 씩 이동하게 하고싶음
[🔗 참고자료](https://chpofo.tistory.com/44)

```
  // 스크롤이 이동해야 하는 위치 state
  const [scrollPosition, setScrollPosition] = useState(0);

  function handleScroll(e: WheelEvent) {
   // WheelEvent 기본 동작 막기
    e.preventDefault();

    // 🌱 스크롤 방향과 크기 확인
    const delta = e.deltaY;

    //  🪴 현재 창의 높이
    const windowHeight = window.innerHeight;

    if (delta > 0) {
      // 스크롤을 아래로 했을 경우 현재 스크롤 위치 + 창의 높이
      setScrollPosition(scrollPosition + windowHeight);
    } else {
      // 스크롤을 위로 했을 경우 창의 높이 - 스크롤 위치
      // 가장 위에 존재할 시 return
      if (window.screenTop === 0) {
        return;
      } else {
        setScrollPosition(windowHeight - scrollPosition);
      }
    }

    // 🌲 스크롤 위치 설정
    window.scrollTo({
      top: scrollPosition + windowHeight,
      behavior: 'smooth',
    });
  }

🫘  window.addEventListener('wheel', handleScroll, { passive: false });
```

* 🫘
  * window에 Wheel 이벤트 설정하기
  * `{ passive: false }` : 이벤트 리스너가 preventDefault()를 호출할 수 있도록 한다. 기본값이 false이고 true로 지정할 시 preventDefault()를 호출할 수 없다. `e.preventDefault()`로 기본 휠 이벤트를 막을 수 있는 것 같은데 이중으로 못하게 막는 느낌이다.

* 🌱
  * `deltaY`는 마우스 상하 스크롤 방향과 크기를 반환해준다.
  * 읽기 전용 속성
  * 아래로 스크롤 시 양수 반환, 위로 스크롤 시 음수 반환, 스크롤을 안하면 0을 반환
  * 찾아본 블로그에서 safari가 지원을 안한다고 해서 찾아본 결과 현재는 최신 버전들은 지원
  <img src="https://github.com/KIMGEUNDU/Portfolio/assets/126174401/6778e212-365e-4aab-9c41-da4f12476c8b" width=600 />

* 🪴
  * `window.innerHeigh` 는 현재 창의 높이
  <img src="https://plantpot.works/wp-content/uploads/2021/10/getWindowSize.png" width=600 />

* 🌲
  * `window.scrollTop` 은 스크롤 위치 설정
  * `+ windowHeight`를 해주는 이유는 `useState`값으로 스크롤 위치를 변경해주고 있어서 변경 전 state를 사용할 수 있기 때문에 넣어주었음

## 가제 2

## 가제 3