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
