# 해야할 것 들
* 리액트가 dom 렌더링 하는 과정을 이해하자.
* shouldCompnentUpdate를 이해하자.
* 리액트 퍼프를 살펴보자.
* 객체 비교와 shallowCompare 애드온을 보자.
* 조정(reconcilation)

# 들어가기 전에...
이번 장에서는 본격적인 [자바스크립트의 최적화](http://download.microsoft.com/download/B/8/3/B837A8DD-B470-4AF4-A1C1-BF687A2CAC61/session_3_techdays_mini_saturday_0215.pdf)를 다루지는 않습니다. :)

# 조정 프로세스 작동 방식
## 일괄처리
리엑트는 상태 변경 될 때마다 렌더링 됩니다. 이 때 해당 항목(노드)에 대해서 즉시 업데이트 하지 않는 대신 '더티'로 표시합니다. 즉, 상태를 변경해도 즉시 효과가 나타나지는 않으며, 리액트는 이벤트 루프를 이용해 변경 사항을 일괄 처리를 통해 렌더링 합니다.
이벤트 루프는 끊임없이 데이터를 배포하며, 호출해야 하는 이벤트 핸들러와 수명주기 메서드를 확인하기 위해 무한 실행되는 자바스크립트 프로세스고, 조정 프로세스를 일괄 처리해 이벤트 루프가 한번 실행 할 때마다 DOM을 한번만 업데이트하는 것이 핵심이다.
  
```javascript
let a = 1;
a = 2;
a = 3;
a = 4;
```
vs    
```javascript
let a = 4;
```
  
이런 정도의 느낌일까요?( 아무튼 DOM 연산 자제는 느립니다. )

## 하위트리 렌더링
이벤트 루프가 끝나면 리액트가 더티 컴포넌트와 이에 포함된 자식을 다시 렌더링 한다. 이 과정에서 변경되지 않은 중첩된 컴포넌트의 render 메서드도 호출된다.(실제 DOM 연산이 아니므로 빠르다고 합니다. =ㅅ=;;)  
이 때 shouldCompnentUpdate메서드를 이용해 렌더링 여부를 결정할 수 있습니다.  
하지만, 리엑트가 기본적으로 빠르므로 불필요한 최적화는 버그를 생성할 수도 있습니다.  
  
# 리엑트 퍼프 
[react perf](https://facebook.github.io/react/docs/perf-ko-KR.html)를 사용하여 성능을 측정할 수 있습니다.    
설치  
```command
npm install --save react-addons-perf
```
  
**개발환경에서만 하도록 합니다!!!**  
  
대부분의 리액트 툴이 그러하듯, 크롬 확장기능도 제공합니다.  
[react perf chrome extension](https://chrome.google.com/webstore/detail/react-perf/hacmcodfllhbnekmghgdlplbdnahmhmm/support)  
  
다만, 자기가 알아서 Perf 객체를 주입하는 건 아니고, 전역에 Perf 객체를 노출 시켜줘야 한답니다. =ㅅ=;;
(제가 만든거 아니네요=ㅅ=;)
```javascript
window.Perf = Perf;
```
  
## shouldCompnentUpdate
return false면 렌더링 하지 않습니다.return true면 렌더링 합니다.
책 참조  
  
# shallowCompare 

https://facebook.github.io/react/docs/shallow-compare.html

# 조정(reconcilation)
[조정](https://facebook.github.io/react/docs/reconciliation-ko-KR.html)