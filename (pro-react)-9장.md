# 해야 할 것 
* 리엑트 테스트 방법 익히기(여기서는 Jest로 합니다.)

# 들어가기 앞서
리액트용 테스트 프레임 워크는 여러가지가 있고, jest 는 여러가지 선택 중 하나이다. 무엇이 최고라고 하긴 어렵겠고, 직접 써보고 생각하는 것이 좋을듯하다. 여기서는 Jest를 기반으로 다룬다.  
  
* [Jest](https://facebook.github.io/jest/)
* [Mocha](https://mochajs.org/)
* [jest vs Mocha](http://andrew.codes/jest-vs-mocha-why-jest-wins/)
* [jest vs Mocha(awesomejs)](https://js.libhunt.com/project/jest/vs/mocha)
* [quora](https://www.quora.com/What-is-the-best-React-testing-platform-other-than-Jest)
* [enzyme](https://github.com/airbnb/enzyme)
* [jsdom](https://github.com/tmpvar/jsdom)

# Jest
## 특징 
* 가상 DOM 지원
* JSX 지원
  
## 설치
```command
npm install --save-dev jest-cli babel-jest
```

## 시작하기 

```javascript
function sum(a, b) {
    return a + b;
}
   
module.exports = sum;
``` 
  
  
```javascript
test('1 + 2는 3이야!', () => {
  const sum = require('../sum');
  expect(sum(1, 2)).toBe(3);
});
```
  
.babelrc  
```javascript
{
  "presets": ["es2015", "react"]
}
```
  
## snapshot test
필요한 package 정의  
  
```javascript
{
 "dependencies": {
   "react": "15.3.0"
 },
 "devDependencies": {
   "babel-jest": "*",
   "babel-polyfill": "*",
   "babel-preset-es2015": "*",
   "babel-preset-react": "*",
   "jest-cli": "*",
   "react-test-renderer": "*"
 },
 "scripts": {
   "test": "jest"
 },
 "jest": {
   "testEnvironment": "node"
 }
}
```
  
테스트 할 코드   
```javascript
import React from 'react';

const STATUS = {
  NORMAL: 'normal',
  HOVERED: 'hovered',
};

export default class Link extends React.Component {

  constructor() {
    super();

    this._onMouseEnter = this._onMouseEnter.bind(this);
    this._onMouseLeave = this._onMouseLeave.bind(this);

    this.state = {
      class: STATUS.NORMAL,
    };
  }

  _onMouseEnter() {
    this.setState({class: STATUS.HOVERED});
  }

  _onMouseLeave() {
    this.setState({class: STATUS.NORMAL});
  }

  render() {
    return (
      <a
        className={this.state.class}
        href={this.props.page || '#'}
        onMouseEnter={this._onMouseEnter}
        onMouseLeave={this._onMouseLeave}>
        {this.props.children}
      </a>
    );
  }

}
```
  
테스트 코드
```javascript
'use strict';

import React from 'react';
import Link from '../Link.react';
import renderer from 'react-test-renderer';

it('renders correctly', () => {
  const tree = renderer.create(
    <Link page="http://www.facebook.com">Facebook</Link>
  ).toJSON();
  expect(tree).toMatchSnapshot();
});

it('renders as an anchor when no page is set', () => {
  const tree = renderer.create(
    <Link>Facebook</Link>
  ).toJSON();
  expect(tree).toMatchSnapshot();
});

it('properly escapes quotes', () => {
  const tree = renderer.create(
    <Link>{'"Facebook" \\\'is \\ \'awesome\''}</Link>
  ).toJSON();
  expect(tree).toMatchSnapshot();
});

it('changes the class when hovered', () => {
  const component = renderer.create(
    <Link page="http://www.facebook.com">Facebook</Link>
  );
  let tree = component.toJSON();
  expect(tree).toMatchSnapshot();

  // manually trigger the callback
  tree.props.onMouseEnter();
  // re-rendering
  tree = component.toJSON();
  expect(tree).toMatchSnapshot();

  // manually trigger the callback
  tree.props.onMouseLeave();
  // re-rendering
  tree = component.toJSON();
  expect(tree).toMatchSnapshot();
});
```
이건 뭐???  
스냅샷 테스트는 테스트 시 지정된 경로에 스냇샷을 만들고 다음 번 테스트에 비교하여 틀렷을 경우 테스트를 실패시킨다.  
만일 다음 테스트가 옳다고 한다면 jest -u로 업데이트 할 수 있다.  
  
## Dom Test
```javascript
import React from 'react';

export default class CheckboxWithLabel extends React.Component {

  constructor(props) {
    super(props);
    this.state = {isChecked: false};

    // bind manually because React class components don't auto-bind
    // http://facebook.github.io/react/blog/2015/01/27/react-v0.13.0-beta-1.html#autobinding
    this.onChange = this.onChange.bind(this);
  }

  onChange() {
    this.setState({isChecked: !this.state.isChecked});
  }

  render() {
    return (
      <label>
        <input
          type="checkbox"
          checked={this.state.isChecked}
          onChange={this.onChange}
        />
        {this.state.isChecked ? this.props.labelOn : this.props.labelOff}
      </label>
    );
  }
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import TestUtils from 'react-addons-test-utils';
import CheckboxWithLabel from '../CheckboxWithLabel';

it('CheckboxWithLabel changes the text after click', () => {
  // Render a checkbox with label in the document
  const checkbox = TestUtils.renderIntoDocument(
    <CheckboxWithLabel labelOn="On" labelOff="Off" />
  );

  const checkboxNode = ReactDOM.findDOMNode(checkbox);

  // Verify that it's Off by default
  expect(checkboxNode.textContent).toEqual('Off');

  // Simulate a click and verify that it is now On
  TestUtils.Simulate.change(
    TestUtils.findRenderedDOMComponentWithTag(checkbox, 'input')
  );
  expect(checkboxNode.textContent).toEqual('On');
});
```

[리엑트 테스트 유틸](https://facebook.github.io/react/docs/test-utils-ko-KR.html)  
[basic test](https://facebook.github.io/jest/docs/api.html#basic-testing)  
[expect](https://facebook.github.io/jest/docs/api.html#expect-value)  
[finddomnode](https://facebook.github.io/react/docs/top-level-api-ko-KR.html#reactdom.finddomnode)  

#참고 자료

* [Jest](https://facebook.github.io/jest/)
* [Mocha](https://mochajs.org/)
* [jest vs Mocha](http://andrew.codes/jest-vs-mocha-why-jest-wins/)
* [jest vs Mocha(awesomejs)](https://js.libhunt.com/project/jest/vs/mocha)
* [quora](https://www.quora.com/What-is-the-best-React-testing-platform-other-than-Jest)
* [enzyme](https://github.com/airbnb/enzyme)
* [jsdom](https://github.com/tmpvar/jsdom)
* []