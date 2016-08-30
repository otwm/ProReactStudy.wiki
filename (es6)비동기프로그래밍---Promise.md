## 비동기 프로그래밍 - Promise

- 자바스크립트의 실행 구조
- 기존 방법의 까다로운 점
- 프라미스 소개
- 프라미스 사용해보기
- 프라미스 관련 메소드

## 자바스크립트 실행 구조
자바스크립트 코드는 싱글 스레드로 작동한다. 브라우저에 접속한 각 웹사이트는 스레드 하나를 메인 스레드로 잡은 채 웹 소스 파일을 내려 받고 파싱, 실행한다.

메인 스레드에는 한번에 하나씩 비동기 작업을 수행하기 위해 큐를 둔다. 

이벤트 처리기, 콜백 등을 큐에 쌓을 수 있습니다. AJAX 요청/응답 이벤트 발생, 타이머 등록 등이 일어나면 큐에 새 작업을 추가한다. 

실행 시간이 오래 걸리는 작업이 섞이면 큐의 다른 작업들과 메인 스크립트를 멈추게 할 수 있다.

![Sing Thread](http://cfile30.uf.tistory.com/image/144BFE3550A72ECE182992)


## 기존 방법이 까다로운 점
ES5는 이벤트와 콜백이라는 두 가지 비동기 코드 작성 패턴을 지원한다. 
보통 비동기 작업을 시작하고 이벤트 처리기를 등록하거나, 콜백을 전달해서 작업이 끝난 후 실행되도록 코딩한다.

이벤트를 포함한 비동기 자바스크립트 API는 처리 후 성공/실패에 따른 처리기를 각각 등록한다.

[예제](https://jsfiddle.net/majestin/4ch5Lma5/)

성공하면 load, 실패하면 error 이벤트 처리기를 각각 호출한다.

것보기엔 문제가 없어보이지만 여기서 이벤트가 개입된 코드를 작성한다면...

1. 비동기 실행 코드 블록 마다 일일이 이벤트 처리기를 붙여야 한다. try ...catch문 하나로 전체 코드를 감싸지 못하니 예외를 골라내기가 매우 어렵다.
2. 중첩된 함수 호출 탓에 코드를 따라가기 어렵고 읽기 힘들다.
3. 프로그램의 다른 부분에서 특정 비동기 작업이 완료됐는지, 중단됐는지, 아니면 아직 실행 중인지 알려면 해당하는 사용자 변수를 어딘가엔 두어야 한다. 사실 상 비동기 작업의 상태를 파악하기가 쉽지 않다.

[예제](https://jsfiddle.net/majestin/z2phyqot/2/)

콜백을 이용한 비동기 자바스크립트 API는 성공/에러 콜백을 모두 넘기고 성공 여부에 따라 어느 한쪽을 호출한다. 제이쿼리로 AJAX 요청을 할 때는 성공과 실패, 각 경우에 해당하는 콜백도 같이 넘긴다. 

[예제](https://jsfiddle.net/majestin/7cyye515/)

1. try/catch 문을 여러 개 써야하므로 예외를 잡기 어렵다.
2. 중첩된 함수 호출을 따라가야 하므로 가독성이 현저히 떨어진다.
3. 비동기 작업 상태를 유지하기 어렵다. 제이쿼리 AJAX, 또는 다른 비동기 작업이 여러 개 중첩되면 문제는 더욱 복잡해진다.


## 프라미스 소개
전통적인 콜백 패턴이 가진 단점을 일부 보완하며 비동기 처리 시점을 명확하게 표현하도록 한다.

Promise는 비동기 처리 로직을 추상화한 객체와 그것을 조적하는 방식을 말한다.

Promise 패턴을 사용하면 비동기 작업들을 순차적으로 진행하거나 예외처리에 대한 구조가 탄탄하기 때문에 오류가 발생했을 때 보다 가시적으로 관리해줄 수 있는 장점이 있다.

프라미스는 네 가지 상태값을 가진다.

이룸 Fullfilled : 연산이 성공적으로 완료되었음을 나타냄.

버림 Rejected : 연산이 실패되었음을 나타냄.

미결 Pending : resolve 콜백과, reject 콜백 실행 전 상태.

확정 Settled : 미결 상태가 아닌, 이룸/버림 중 한쪽에 도달 확정 상태.

## 프라미스 사용해보기 

then(onFulfilled, onRejected) 메소드

프라미스 객체의 then() 메소드에는 fulfilled, rejected 처리 이후 수행할 작업을 넣는다.

각각 onFulfilled, onRejected 2개의 인자를 받는다. 

onFullfiled 콜백은 성공할 경우, onRejected 콜백은 실패할 경우 각각 실행된다.

onRejected는 실행자 스코프 내에서 예외가 발생해도 실행되므로 마치 예외 처리기처럼 작동한다.

then()에 전한 콜백은 비동기 실행된다.

[예제](https://jsfiddle.net/majestin/kw7z32xk/6/)

![Promise 패턴](https://mdn.mozillademos.org/files/8633/promises.png)



## 프라미스 관련 메서드 
####catch(onRejected) 메서드

then() 메소드로 다른 기능 없이 에러/예외만 처리하고자 할 때는 catch() 메서드를 쓴다.

```
promise.then(unll, function(reason) {

});

promise.catch(function(reason){

});

![catch 메서드](http://cfile23.uf.tistory.com/image/257CF64C5444D93006ED4D)

asyncThing1()
	.then(function() { return asyncThing2();})
	.then(function() { return asyncThing3();})
	.catch(function(err) { return asyncRecovery1();})

	.then(function() { return asyncThing4();}, function(err) { return asyncRecovery2(); })
	.catch(function(err) { console.log("Don't worry about it");})

	.then(function() { console.log("All done!");});
	
```



####Promise.all(value) 메서드
all()는 주어진 프라미스가 모두 이루어질때 새로운 프라미스를 반환하는 메서드다.

[예제](https://jsfiddle.net/majestin/sf9go2n3/)




##QUIZ

[예제](https://jsfiddle.net/majestin/anoL1gnw/)




### 참고
[ECMAScript 6 길들이기](http://www.yes24.com/24/goods/23904865)

[nhnent github / fe.javascript / promise](https://github.com/nhnent/fe.javascript/wiki/August-31-%E2%80%94-September-4,-2015)

[marocchino github](https://gist.github.com/marocchino/841e2ff62f59f420f9d9)

[toast meetup! - ES6의 제너레이터를 사용한 비동기 프로그래밍](http://meetup.toast.com/posts/73)

[MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise)




