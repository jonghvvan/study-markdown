# 자바스크립트 핵심 정리

## 1. 흔하게 발생하는 에러

| 에러 메시지                                           | 원인                       | 오타 위치   |
| ----------------------------------------------------- | -------------------------- | ----------- |
| `Uncaught ReferenceError: console is not defined`     | `console` 오타             | `console`   |
| `Uncaught TypeError: console.lg is not a function`    | `log`를 `lg`로 오타        | `log`       |
| `Uncaught SyntaxError: missing ) after argument list` | 괄호/따옴표 누락           | 괄호/따옴표 |
| `Uncaught SyntaxError: Invalid or unexpected token`   | 따옴표 짝 불일치/문법 오류 | 따옴표/문법 |

## 2. 인터프리터 방식 (REPL)

- **REPL (Read-Eval-Print Loop)**: 코드를 한 줄씩 읽고, 평가하고, 결과를 출력한 뒤 다음 입력을 기다리는 방식.
- 웹 브라우저 콘솔은 REPL 환경.

## 3. 자료형

### 3.1. 자료형 종류

- `string`, `number`, `bigint`, `boolean`, `symbol`, `undefined`, `null`

### 3.2. `typeof`

- 값의 타입 확인: `typeof NaN // "number"`

### 3.3. 문자열 (string)

- 문자들의 나열. 빈 문자열 (`''`)과 띄어쓰기 (`' '`)는 다름.
- 따옴표 (`'`), 쌍따옴표 (`"`), 백틱 (```) 사용.
- 백틱은 **템플릿 리터럴**로 사용.
- 문자열 연결: `+` 연산자 (`"a" + "b" // "ab"`).
- 문자 코드 확인: `charCodeAt()` (`"a".charCodeAt(0) // 97`).

### 3.4. 숫자형 (number)

- 정수, 실수, 지수 표기법 (`5e4 // 50000`, `5e-3 // 0.005`).
- 진법:
  - 2진법: `0b11 // 3`
  - 8진법: `0o15 // 13`
  - 16진법: `0x1c // 28`
- 문자열 → 숫자 변환:
  - `parseInt("11", 2) // 3` (진법 지정 가능)
  - `parseFloat("1.5") // 1.5`
  - `Number("abc") // NaN`
- `NaN`: 숫자가 아님, `typeof NaN // "number"`.

### 3.5. 무한 (Infinity)

- `1 / 0 // Infinity`, `1 / 0 // -Infinity`.
- `typeof Infinity // "number"`.
- 무한 연산: `Infinity + 1 // Infinity`, `Infinity - Infinity // NaN`, `0 / 0 // NaN`.

### 3.6. 실수 연산 주의점

- 2진법으로 인해 근삿값 저장: `0.1 + 0.2 // 0.30000000000000004`.

### 3.7. 불 값 (boolean)

- `true`, `false`.
- `NaN` 비교: `NaN === NaN // false`.
- 문자열 비교:
  - `"a" > "b" // false` (문자 코드: `a=97`, `b=98`).
  - `"ad" > "ab" // true` (첫 글자 같으면 다음 글자 비교).

### 3.8. 비교 연산자

- `==` (값 비교), `===` (값+타입 비교).
- `!=`, `!==` (부등 비교).

### 3.9. 논리 연산자

- `&&` (AND), `||` (OR), `!` (NOT).
- `!!`로 불 값 변환: `!!"a" // true`.
- **거짓이 되는 값**: `false`, `''`, `0`, `NaN`, `undefined`, `null`.
- 논리 연산자 동작:
  - `5 && 4 // 4` (앞이 참 → 뒤 값 반환).
  - `'' && 6 // ''` (앞이 거짓 → 앞 값 반환).
  - `5 || 4 // 5` (앞이 참 → 앞 값 반환).
  - `'' || 6 // 6` (앞이 거짓 → 뒤 값 반환).

### 3.10. `??` 연산자

- `null` 또는 `undefined`일 때 뒤 값 반환: `null ?? 5 // 5`.

### 3.11. 빈 값

- `undefined`: `undefined` 타입, `!!undefined // false`.
- `null`: `object` 타입, `!!null // false`.
- 비교: `undefined == null // true`, `undefined === null // false`.

## 4. 변수

- **선언**: `let`, `const`, `var`.
- **let**: 블록 스코프, 재선언 불가, 재할당 가능, 초기화 생략 시 `undefined`.
- **const**: 블록 스코프, 초기화 필수, 재할당 불가 (내부 속성/요소는 수정 가능).
- **var**: 함수 스코프, 재선언 가능.

## 5. 조건문

### 5.1. if 문

```jsx
const score = 90
if (score >= 90) "A+"
else if (score >= 80) "A"
else if (score >= 70) "B+"
else if (score >= 60) "B"
else "F"
```

- **중첩 if**는 가독성을 위해 펴는 것이 좋음:

```jsx
if (first && second) { ... }
else if (first) { ... }
else { ... }
```

### 5.2. switch 문

```jsx
let value = "F"
switch (value) {
  case "A":
    "A"
    break
  case "B":
    "B"
    break
  default:
    "어느 것도 일치하지 않음"
}
```

### 5.3. 삼항 연산자

```jsx
let value = 5 > 0 ? "참입니다" : "거짓입니다"
```

- 중첩 삼항 연산자 (가독성 위해 괄호/들여쓰기 추천):

```jsx
let value = condition1
  ? condition2
    ? "둘 다 참"
    : "condition1만 참"
  : "condition1이 거짓"
```

## 6. 반복문

### 6.1. while 문

```jsx
let i = 1
while (i <= 100) {
  console.log("Hello, while!")
  i++
}
```

### 6.2. for 문

```jsx
for (let i = 0; i < 100; i++) {
  console.log("Hello, for!")
}
```

- **break**: 반복문 종료.
- **continue**: 현재 반복 건너뛰기.

### 6.3. 중첩 반복문

```jsx
for (let i = 0; i < 5; i++) {
  if (i % 2 === 0) continue
  for (let j = 0; j < 5; j++) {
    if (j % 2 === 0) continue
    console.log(i, j)
  }
}
```

### 6.4. 홀수 구구단

```jsx
for (let i = 1; i < 10; i += 2) {
  for (let j = 1; j < 10; j += 2) {
    console.log(`${i} * ${j} = ${i * j}`)
  }
}
```

## 7. 객체

### 7.1. 배열

- **생성**: `const arr = ['a', 'b', 'c'];`
- **접근**: `arr[0] // 'a'`, `arr.at(-1) // 'c'`.
- **길이**: `arr.length // 3`.
- **추가**:
  - 맨 뒤: `arr.push('d')`.
  - 맨 앞: `arr.unshift('x')`.
  - 중간: `arr.splice(1, 0, 'y')`.
- **삭제**:
  - 마지막: `arr.pop()`.
  - 첫 번째: `arr.shift()`.
  - 중간: `arr.splice(1, 1)`.
- **const 배열 수정 가능성**: `const`는 재할당만 막음, 내부 요소 수정 가능.
- **검색**:
  - `includes('a') // true`.
  - `indexOf('b') // 1`, `lastIndexOf('b') // 1`.
- **자르기**: `arr.slice(1, 3) // ['b', 'c']`.
- **합치기**: `arr.concat(['d', 'e']) // ['a', 'b', 'c', 'd', 'e']`.
- **문자열 변환**:
  - `arr.join('') // 'abc'`.
  - `arr.join('x') // 'axbxc'`.
- **문자열 → 배열**: `'abc'.split('') // ['a', 'b', 'c']`.

### 7.2. 이차원 배열

```jsx
const arr = Array(5)
  .fill()
  .map(() => Array(4).fill(1))
```

### 7.3. 배열 메서드

- **flat()**: `[[1,2],[3,4]].flat() // [1,2,3,4]`.
- **fill()**: `Array(5).fill(1) // [1,1,1,1,1]`.
- **map()**: `Array(5).fill().map((v, i) => i + 1) // [1,2,3,4,5]`.
- **Set**: 중복 제거 (`new Set([1,1,2]) // Set {1, 2}`).
  - 배열로 변환: `Array.from(new Set([1,1,2])) // [1,2]`.

## 8. 함수

### 8.1. 선언

- 함수 선언문: `function a() {}`
- 함수 표현식: `const b = function() {}`, `const c = () => {}`
- 익명 함수: 이름 없는 함수.

### 8.2. 호출

```jsx
function a() {
  return 10
}
a() // 10
```

### 8.3. return

- 반환값 지정: `return 10`.
- 함수 중단: `return` 이후 코드는 실행 안 됨.

### 8.4. 매개변수와 인수

```jsx
const multiply = (x, y, z) => x * y * z
multiply(2, 3, 4) // 24
```

### 8.5. 순수 함수

- 외부 값 참조 X:

```jsx
function minus(x, y) {
  return (x - y) * 100
}
```

### 8.6. 고차 함수

- 함수를 반환하는 함수:

```jsx
const hof = (a) => (b) => (c) => a + b * c
hof(3)(4)(5) // 23
```

## 9. 객체 (Object)

- **생성**: `const obj = { name: 'winter', age: 24 };`
- **접근**: `obj.name`, `obj['name']`.
- **추가**: `obj.newProp = 'value'`.
- **삭제**: `delete obj.newProp`.
- **메서드**:

```jsx
const debug = {
  log(value) {
    console.log(value)
  },
}
debug.log("Hello") // Hello
```

- **비교**: `{a:1} === {a:1} // false` (새 객체 생성).
- **옵셔널 체이닝**: `obj?.prop` (존재하지 않으면 `undefined`).
- **참조**:
  - `const a = {name: 'winter'}; const b = a; b.name = 'hero'; a.name // 'hero'`.
- **복사**:
  - 얕은 복사: `[...arr]`, `arr.slice()`, `arr.concat()`.
  - 깊은 복사: `JSON.parse(JSON.stringify(arr))`.
- **구조 분해 할당**:

```jsx
const { name, age } = { name: "winter", age: 24 }
const [a, b] = [1, 2]
```

### 9.1. 유사 배열 객체

```jsx
const arrLike = { 0: "a", 1: "b", length: 2 }
Array.from(arrLike).indexOf("a") // 0
```

### 9.2. 배열 메서드 심화

- **forEach**: `arr.forEach((v, i) => console.log(v, i))`.
- **map**: `arr.map(v => v * 2)`.
- **find**: `arr.find(v => v > 1) // 첫 번째 일치 요소`.
- **findIndex**: `arr.findIndex(v => v > 1) // 첫 번째 일치 인덱스`.
- **filter**: `arr.filter(v => v % 2 === 0) // 조건 만족 요소 배열`.
- **sort**: `arr.sort((a, b) => a - b) // 오름차순`.
- **reduce**:

```jsx
;[1, 2, 3].reduce((a, c) => a + c, 0) // 6
;[1, 2, 3].reduce((a, c) => {
  a[c] = c * 10
  return a
}, {}) // {1:10, 2:20, 3:30}
```

- **every/some**:
  - `every(v => v !== null) // 모두 조건 만족`.
  - `some(v => v !== null) // 하나라도 조건 만족`.

## 10. 클래스

- **정의**:

```jsx
class Human {
  constructor(name, age) {
    this.name = name
    this.age = age
  }
  printName() {
    console.log(this.name)
  }
}
```

- **상속**:

```jsx
class Developer extends Human {
  constructor(name, age, languages) {
    super(name, age)
    this.availableLanguages = languages
  }
  showAvailableLanguages() {
    console.log(this.availableLanguages)
  }
}
```

## 11. 비동기와 타이머

- **동기**: 작업 순차 실행.
- **비동기**: 작업 병렬 실행.
- **setTimeout**:

```jsx
setTimeout(() => console.log("2초 후"), 2000)
```

- **setInterval**:

```jsx
setInterval(() => console.log("2초마다"), 2000)
```

- **clearTimeout/clearInterval**:

```jsx
const id = setTimeout(() => {}, 0)
clearTimeout(id)
```

## 12. 스코프와 클로저

- **스코프**:
  - `var`: 함수 스코프.
  - `let/const`: 블록 스코프.
- **클로저**: 외부 변수 접근 함수.
  - `const func = (msg) => () => console.log(msg);`.
- **var vs let in for**:

```jsx
for (var i = 0; i < 4; i++) {
  setTimeout(() => console.log(i), 1000 * (i + 1)) // 4, 4, 4, 4
}
for (let i = 0; i < 4; i++) {
  setTimeout(() => console.log(i), 1000 * (i + 1)) // 0, 1, 2, 3
}
```

- **해결법**:
  - 고차 함수:

```jsx
function helper(j) {
  return () => console.log(j)
}
for (var i = 0; i < 4; i++) setTimeout(helper(i), 1000 * (i + 1))
```

- `forEach`: `arr.forEach((v, i) => setTimeout(() => console.log(i), 1000 * (i + 1)));`.

## 13. this

- 기본: `window` 객체.
- 객체 메서드: 해당 객체 (`obj.method() // obj`).
- 생성자 함수: `new`로 생성된 객체.
- `bind()`: `this` 강제 지정 (`func.bind(obj)()`).
- 화살표 함수: 선언 시점의 `this` 유지.

## 14. switch 주의점

- 같은 블록 내 동일 변수명 선언 시 에러:

```jsx
switch (type) {
  case "a": {
    let name = "winter"
    break
  }
  case "b": {
    let name = "leo"
    break
  }
}
```

## **호출 스택(Call Stack)**

- **정의:** 호출 스택은 함수가 호출되는 순서를 추적하는 자료구조입니다.
- **구조:** 스택(Last-In, First-Out, LIFO) 구조로, 가장 마지막에 호출된 함수가 먼저 실행을 마치고 스택에서 빠져나갑니다.
- **동작 방식:**
  1. 함수가 호출되면, 그 함수의 실행 컨텍스트(상태 정보)가 스택에 쌓입니다.
  2. 함수 실행이 끝나면 스택에서 제거됩니다.
  3. 또 다른 함수 호출 시, 기존 함수 위에 쌓입니다.
- **예시:**
  ```jsx
  function first() {
    second()
    console.log("first")
  }
  function second() {
    console.log("second")
  }
  first()
  ```
  - 호출 순서: **`first()`** → **`second()`** → **`console.log('second')`** → **`console.log('first')`**.

## **이벤트 루프(Event Loop)**

- **정의:** 이벤트 루프는 자바스크립트의 비동기 처리를 관리하는 메커니즘입니다. 싱글 스레드 특성상 동기 코드와 비동기 코드(예: setTimeout, Promise) 간의 실행 순서를 정리해줍니다.
- **동작 과정:**
  1. **호출 스택이 비워질 때까지** 현재 실행 중인 동기 작업을 처리합니다.
  2. \*태스크 큐(Task Queue)\*\*에 쌓여 있는 콜백(예: setTimeout 콜백, 이벤트 핸들러)이 있다면, 호출 스택이 비어있는 순간 큐에서 꺼내 실행합니다.
  3. 이 과정을 계속 반복합니다.
- **예시:**
  ```jsx
  console.log("A")
  setTimeout(() => console.log("B"), 0)
  console.log("C")
  ```
  - 실행 순서: **`'A'`** → **`'C'`** → **`'B'`**
    (setTimeout 콜백은 태스크 큐로 이동했다가, 호출 스택이 비워질 때 이벤트 루프가 실행시킴)

## **요약**

- **호출 스택:** 현재 실행 중이거나 대기 중인 함수들의 순서를 관리.
- **이벤트 루프:** 동기 작업과 비동기 작업의 실행 시점을 조율하여 자바스크립트가 논블로킹 환경에서 동작하도록 해 줌.
- **비유:**
  - 호출 스택 = 작업해야 할 일의 ‘To-do List’
  - 이벤트 루프 = ‘To-do List’가 비었는지 확인하고, 대기중인 일이 있으면 새로운 일을 꺼내오는 일꾼.

## 재귀 함수

어떤 함수가 내부에서 자기 자신을 다시 호출하는 함수를 재귀 함수라고 한다.

```jsx
let i = 0
function recurse() {
  i++
  recurse()
}
recurse()
// Uncaught RangeError: Maximum call stack size exceeded
```

- **문제**: 재귀 함수를 사용하다 보면 Maximum call stack size exceeded 에러 메시지를 자주 볼 수 있다.
- **이유**: 호출 스택은 담을 수 있는 크기가 정해져 있다(웹 브라우저마다 호출 스택의 크기가 다름).
  1. recurse() 함수를 호출하면 호출 스택에 recurse() 함수가 들어간다.
  2. recurse() 함수가 종료되어 호출 스택에서 나가기 전에 다른 recurse() 함수가 호출 스택에 들어간다.
  3. 이전에 들어간 recurse() 함수가 빠져나가기 전에 그 위에 다시 recurse() 함수가 계속 쌓이니 순식간에 스택이 꽉 차게 된다.
  4. 이 상태에서 함수 하나를 더 넣으면 스택이 터지며 에러가 발생한다.
- **해결 방법**
  만약 함수가 호출 스택의 최대 크기보다 더 쌓여야 한다면 어떻게 해야 할까? 여러 해결 방법이 있는데, 비동기 함수를 사용하는 방법이 가장 간단하다. 재귀 함수의 내부를 대표적인 비동기 함수인 setTimeout()으로 감싸고 시간은 0초로 해서 즉시 호출되게 하면 된다.
  ```jsx
  let i = 0
  function recurse() {
    i++
    if (i > 20000) return
    setTimeout(recurse, 0)
  }
  recurse()
  ```
  recurse() 함수 안에 setTimeout()을 사용하면 백그라운드로 타이머와 함께 콜백 함수를 보낼 수 있다. 백그라운드로 콜백 함수가 보내지면 setTimeout(), recurse(), (anonymouse) 함수가 순서대로 종료된다.
  타이머가 0초로 설정되어 있으므로 백그라운드에 들어가는 순간 함수는 바로 태스크 큐로 보내진다.
  이제 호출 스택이 비었으니 이벤트 루프가 타이머의 콜백 함수를 호출 스택으로 올리고, 타이머의 콜백 함수인 recurse()가 다시 실행된다. recurse() 내부의 타이머는 다시 백그라운드에 보내진다.
  호출 스택에 recurse()가 2개 이상 쌓이지 않으니 호출 스택의 크기를 초과할 일이 없다.

## 프로미스와 async/await

- **프로미스**

프로미스는 Promise라는 클래스를 사용하는 문법이다. 콜백 함수의 매개변수로 resolve()와 reject() 함수가 있다. resolve()를 호출하면 프로미스가 성공한 것이고, rejct()를 호출하면 프로미스가 실패한 것이다.

```jsx
const <프로미스 객체> = new Promise((resolve, reject) => {
	resolve();

	// 또는

	reject();
});
```

프로미스 객체에는 then() 메서드나 catch()를 붙일 수 있다. resolve()의 인수로 전달한 값은 then() 콜백 함수의 매개변수로 전달되고, rejct()의 인수로 전달한 값은 catch() 콜백 함수의 매개변수로 전달된다.

```jsx
const p1 = new Promise((resolve, reject) => {
	resolve('success');
});
p1.then((data) => console.log(data); // success

const p2 = new Promise((resolve, reject) => {
	rejct('error');
});
p2.catch((error) => console.log(error)); // error
```

reject()를 호출했는데 catch() 메서드를 붙이지 않으면 에러가 발생한다.

```jsx
const p2 = new Promise((resolve, reject) => {
  reject("error")
}) // Uncaught (in promise) error
```

- 프로미스 예시

```jsx
const timerId = setTimeout(() => {
  console.log("0초 뒤에 실행됩니다.")
}, 0)
```

이런 비동기 코드를 프로미스 문법으로 전환하면 다음과 같다:

```jsx
const setTimeoutPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve()
  }, 0)
})
setTimeoutPromise.then(() => {
  console.log("0초 뒤에 실행됩니다.")
})
```

- 좀 더 범용적인 setTimeoutPromise

```jsx
const setTiemoutPromise = (ms) =>
  new Promise((resolve, reject) => {
    setTimeout(resolve, ms)
  })
setTimeoutPromise(3000).then(() => {
  console.log("3초 뒤에 실행됩니다.")
})
```

setTimeoutPromise를 함수로 바꿨다. setTimeoutPromise()는 setTimeout() 함수에 필요한 ms를 인수로 받는 고차 함수다. 즉, setTimeoutPromise(1000)은 다음과 같은 의미다.

```jsx
new Promise((resolve, reject) => {
  setTimeout(resolve, 1000)
})
```

고차 함수는 함수 호출 부분을 함수의 반환값으로 대체하면 이해하기 쉬운데, 여기서 setTimeout(resolve, 1000)은 setTimeout(() ⇒ resolve(), 1000)과 같다. 그래서 프로미스는 실행된 결과 값을 저장하고 있으며 언제든지 필요할 때 그 값을 꺼낼 수 있는 객체라고 말할 수 있다.

프로미스 문법의 장점은 then()이나 catch() 메서드를 나중에 붙일 수 있다는 것이다.

```jsx
const p1 = new Promise((resolve, reject) => {
  resolve("프로미스 작업을 합니다.")
})
console.log("다른 일을")
console.log("열심히")
console.log("하다가")
p1.then(console.log)
// 다른 일을
// 열심히
// 하다가
// 프로미스 작업을 합니다.
```

then()이나 catch()를 연달아서 사용할 수도 있다.

```jsx
const promise = setTimeoutPromise(0)
promise
  .then(() => {
    return "a"
  })
  .then((data) => {
    console.log(data) // a
    return "b"
  })
  .then((data) => {
    console.log(data) // b
  })
```

finally() 메서드도 있다.

```jsx
const promise = setTimeoutPromise(0)
promise
  .then(() => {
    console.log("0초 뒤에 실행됩니다.")
  })
  .catch((err) => {
    console.log("에러 발생 시 실행됩니다.")
  })
  .finally((err) => {
    console.log("성공이든 실패든 무조건 실행됩니다.")
  })
```

- **용어**
  - fulfilled: 성공
  - rejected: 실패
  - pending: 결과를 기다리는 중
- 프로미스도 비동기 코드인데 이벤트 루프를 사용할까?

정답은 ‘사용한다’이다. 프로미스가 resolve()나 reject()되는 순간 then()이나 catch()의 콜백 함수가 태스크 큐에 들어간다.

호출 스택이 비면 이벤트 루프가 태스크 큐의 함수를 하나씩 호출 스택으로 보내는데, 이때 태스크 큐에 있는 프로미스 콜백 함수는 프로미스가 아닌 콜백 함수보다 먼저 호출 스택으로 올라간다.

프로미스 콜백 함수의 우선순위가 더 높다고 이해하면 된다.

```jsx
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    console.log("나는 나중에")
  }, 0)
  resolve()
})
promise.then(() => {
  console.log("내가 먼저")
})
// 내가 먼저
// 나는 나중에
```

순서상 setTimeout()의 콜백 함수가 태스크 큐에 들어간 뒤, then()의 콜백 함수가 태스크 큐에 들어간다. 하지만 then()의 콜백 함수가 더 먼저 실행된다.

- async/await

프로미스로 작성된 코드는 여전히 코드의 작성 순서와 실행 순서가 다르다.

```jsx
const setTimeoutPromise = (ms) =>
  new Promise((resolve, reject) => {
    setTimeout(resolve, ms)
  })
setTimeoutPromise(1000).then(() => {
  console.log("1초 뒤에 실행됩니다.")
})
console.log("내가 먼저")
// 내가 먼저
// 1초 뒤에 실행됩니다.
```

- async/await으로 개선

```jsx
const setTimeoutPromise = (ms) =>
  new Promise((resolve, reject) => {
    setTimeout(resolve, ms)
  })
await setTimeoutPromise(1000)
console.log("1초 뒤에 실행됩니다.")
console.log("내가 나중에")
// 1초 뒤에 실행됩니다.
// 내가 나중에
```

await는 프로미스가 resolve()할 때까지 기다리라는 뜻이다. await를 사용하면 프로미스인 비동기 코드를 순서대로 실행하게 만들 수 있다.

단, 프로미스가 아닌 비동기 코드에 await를 적용하는 것은 의미가 없다.

```jsx
await setTimeout(() => {
  console.log("1초 뒤에 실행됩니다.")
}, 1000)
console.log("내가 먼저")
// 내가 먼저
// 1초 뒤에 실행됩니다.
```

이럴 때는 setTimeout()을 프로미스로 바꾼 뒤 await를 붙이면 된다.

또한, 함수 내부에서 await를 사용하려고 하면 에러가 발생한다.

```jsx
function main() {
	await setTimeoutPromise(1000);
}
main(); // error
```

main() 함수를 async 함수로 전환해야 한다.

```jsx
async function main() {
  await setTimeoutPromise(1000)
}
main()
```

```jsx
const main = async () => {
  await setTimeoutPromise(1000)
}
```

### setTimeoutPromise를 사용해 프로미스 코드를 async/await 문법으로 변경해보자.

```jsx
setTimeoutPromise(0)
  .then(() => {
    return "a"
  })
  .then((data1) => {
    console.log(data1)
    return "b"
  })
  .then((data2) => {
    console.log(data2)
  })
```

```jsx
await setTimeoutPromise(0)

const data1 = await "a"
console.log(data1)

const data2 = await "b"
console.log(data2)
```

제로초는 이렇게 했지만, 개인적으론 ‘a’, ‘b’가 비동기가 아니다. 그래서 이렇게 하면 어떨까?:

```jsx
async function run() {
  await setTimeoutPromise(0)
  const data1 = "a"
  console.log(data1)
  const data2 = "b"
  console.log(data2)
}

run()
```

- try-catch 문으로 에러 처리하기

Promise에는 catch()라는 에러 처리 메서드가 있지만 await에는 없다. 그래서 다음 코드는 에러가 발생한다:

```jsx
const p1 = new Promise((resolve, reject) => {
  reject("에러")
})
await p1 // error
```

이때는 try-catch 문으로 감싸 줘야 한다. 그러면 reject()의 인수로 넣었던 값이 catch 문의 error로 전달된다.

```jsx
const p1 = new Promise((resolve, reject) => {
  reject("에러")
})
try {
  await p1
} catch (error) {
  console.log(error)
}
// 에러!
```

```jsx
const p1 = new Promise((resolve, reject) => {
  reject("에러")
})
try {
  await p1
} catch (error) {
  console.log("에러인 경우")
} finally {
  console.log("성공이든 에러든 마지막에 실행됩니다.")
}
```
