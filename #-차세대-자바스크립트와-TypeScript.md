# 차세대 자바스크립트와 TypeScript

- let, const, 화살표 함수, 디스트럭처링 구문, 스프레드 연산자 등을 모르면 여기서 배워요~ 하는 파트임.
- 이미 우리는 리액트 스터디 하면서 했기에 간단하게 확인하면서 넘어가면 되지 않을까 싶어서 1.5배로 보면서 작성!

### let, const

- const는 키워드로 정의된 변수는 변경할 수 없다.
- let은 var와 비슷하게 값을 변경할 수 있는 변수이지만, 지역 변수이다.
- var는 전역변수로 함수 밖에 만든 변수를 함수에서도 사용할 수 있고 변경된 값을 밖에서도 사용할 수 있다.
- 여기서 오류가 발생하면 런타임을 해야지만 오류가 있는 것을 확인할 수 있는데 타입스크립트가 있으면 컴파일 전에 오류를 알 수 있음.

```typescript
const age = 30;
age = 29; // 오류

function add(a: number, b: number) {
  let result;
  result = a + b;
  return result;
}

if (age > 20) {
  let isOld = true;
}

console.log(isOld); // 오류
```

###

### 화살표 함수

```typescript
const add = (a: number, b: number) => {
  let result;
  result = a + b;
  return result;
};
```

- function 키워드를 쓸때보다 짧아짐.

### 기본값 함수, 매개변수

```typescript
const add = (a: number, b: number = 1) => {
  let result;
  result = a + b;
  return result;
};

add(5);
```

- 위와 같이 b의 기본인자를 1로 세팅하고 add함수에 하나의 인수만을 넣어도 문제가 되지 않음.

```typescript
const add = (a: number = 1, b: number) => {
  let result;
  result = a + b;
  return result;
};

add(5);
```

- a의 인자에 1을 넣고 add를 부르면 에러가 발생함.
- add함수의 5는 현재 a의 인자를 변경시켰고, b의 값을 추가하지 않았기 때문임.
- 그래서 오른쪽부터 기본 값을 설정하면 된다.

### 스프레드 연산자(...)

- 스프레드 연산자는 해당 배열 또는 객체의 모든 요소를 가져와서 값으로 된 목록을 추가하라고 지시하는 연산자
- 객체에서는 복사를 할때 스프레드 연산자를 사용하면 된다.

```typescript
const person = {
  name: "max",
  age: 33,
};

const copiedPerson = person; // 이건 포인터로 같은 값을 보고 있음.
const copiedPerson = { ...person }; // 이게 복사한것.
```

### 나머지 매개변수

- 매개변수를 좀더 유연하게 사용하는 방법으로 ...이름을 사용하면 모든 매개변수를 병합합니다.
- 쉼표로 구분된 값 목록을 배열로 병합합니다.

```typescript
const add = (...number: number[]) => {
  return number.reduce(a, b) => {
    return a+b;
  };
};

add(5, 2, 3, 4, 5, 6);
```

### 배열과 객체 비구조화 할당

- 배열과 객체에서 값을 꺼내올때 디스트럭처링 구문을 사용하여 쉽게 사용하는 방법을 이야기함.

```typescript
const addedNumbers = [3, 4, 5, 6, 7, 8];

const [a, b, ...remainingAdded] = addedNumbers;

console.log(a, b, remainingAdded);
```
