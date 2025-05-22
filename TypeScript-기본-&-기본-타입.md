# TypeScript 기본 & 기본 타입

## using Types

- 자바스크립트와 타입스크립트의 핵심 타임에 대해서 배워보자

  - 숫자에서 1, 5.3 등 정수, 소수점이 있는 숫자등 number 타입을 따른다.
  - 텍스트는 ''. "", `` 모두 string 타입을 따른다.
  - 참과 거짓은 boolean 타입을 따른다.

- 자바스크립트에서 문자열 + 숫자는 문자열로 처리가 된다.

  - 실제로 '5'+2.8 = '52.8'이 된다.
  - 개발자가 이러한 실수는 안하겠지만~~사용자 입력때문에 생길수있음!

- 이렇기에 타입스크립트를 이용하다!
  - 매개변수에 타입을 할당하면 실수를 줄일 수 있기 때문이다.
  - 컴파일 하기 전에 오류를 찾을 수 있다는 점이 강점이다.

## TypeScript 타입 vs. JavaScript 타입

- 자바스크립트도 typeof를 통해서 숫자인지 문자인지 부울인지 확인가능하다.
- 다만 이것을 이용하면 런타임 이후에 입력을 해봤을때 검증 가능하다는 것이다.
- 타입 스크립트는 런타임전에 변수타입이 다르면 잘못된 것을 미리 알 수 있다. 이것이 차이점!

## 중요: 타입은 꼭 소문자로

- 다 소문자로 쓴다는것 잊지 말자

## 숫자 문자열 및 불리언 작업하기

- 자바스크립트와 타입스크립트에서 모든 숫자가 기본적으로 float 실수이다.
- 숫자 말고도 중요한 타입으로 텍스트를 나타내는 string, 참거짓인 boolean이 있다.
  - 비교의 결과는 boolean 타입이 됩니다. n1 !== 'number 이런거

```typescript
function add(n1: number, n2: number, showResult: boolean, phrase: string) {
  // if (typeof n1 !== 'number' || typeof n2 !== 'number') {
  //   throw new Error('Incorrect input!');
  // }
  const result = n1 + n2;
  if (showResult) {
    console.log(phrase + result);
  } else {
    return result;
  }
}

const number1 = 5; // 5.0
const number2 = 2.8;
const printResult = true;
const resultPhrase = "Result is: ";

add(number1, number2, printResult, resultPhrase);
```

## 타입 할당 및 타입 추론하기

- 핵심 타입으로 number, boolean, string을 사용하고 있음.
  - 이건 타입스크립트로 추가된 특별한 문법임. -> 자바스크립트에서는 지원하지 않는 문법임.
  - 타입스크립트에서만 지원하기에 컴파일러에서 잘못 되었는지 확인 할 수 있는 것임.
- 상수로 작성한건 js에서 var로 변경되어있음.
  - 명시적인 타입을 할당하지 않았기 때문임.
  - 그리고 처음 할당한 타입을 가지고 추론도 함.

```typescript
function add(n1: number, n2: number, showResult: boolean, phrase: string) {
  // if (typeof n1 !== 'number' || typeof n2 !== 'number') {
  //   throw new Error('Incorrect input!');
  // }
  const result = n1 + n2;
  if (showResult) {
    console.log(phrase + result);
  } else {
    return result;
  }
}

let number1: number; // 타입 할당
number1 = 5;
const number2 = 2.8;
const printResult = true;
let resultPhrase = "Result is: "; // 타입 추론

add(number1, number2, printResult, resultPhrase);
```

## 객체 타입

- 객체 타입은 {age:30} 이런식으로 중괄호 안에 키:값 형식으로 되어있음.
- 객체 타입안에 키값을 불러올때 없는 키값을 불러오면 타입스크립트에서 오류를 발생함.
- 그리고 타입 할당하는 방법도 있지만, 추론하는 방법으로 작성하는것이 유용함.
- 실제로 js로 변환하면 타입 부분은 사라짐. 결국 타입스크립트에서 확인하기 위한 요소이기에 추론으로 해도 된다고 하는듯함.

```typescript
// const person: {
//   name: string;
//   age: number;
// } = {
const person = {
  name: "Maximilian",
  age: 30,
};

console.log(person.name);
```

## 배열 타입

- 배열은 대괄호 안에 있는 것으로 안에 타입에 맞는 값을 넣을 수 있음.
- string[] 배열이면 안에 string 값만이 들어가야함.
- string이 아닌 값도 들어가는 배열을 만든다면 any[]을 만들면 됨.
- 이걸로 문자열만있다는것을 알수있기에 toUpperCase() 같은 함수를 이용할 수 있고, map()이라는 함수를 사용전에 에러를 확인 할 수 있다.

```typescript
// const person: {
//   name: string;
//   age: number;
// } = {
const person = {
  name: "Maximilian",
  age: 30,
  hobbies: ["Sports", "Cooking"],
};

console.log(person.name);
```

## 튜플 작업하기

- 자바스크립트에서는 없는 튜플 타입을 사용할 수 있다.
  - 배열과 비슷하지만 , 고정 길이 배열이라고 해서 길이 뿐 아니라 타입도 고정할 수 있음.
  - 배열에 2개의 요소로 숫자, 문자열을 넣으면 이 배열은 숫자와 문자열을 넣을 수 있게 됨. -> 이것을 유니언 타입이라고 함.
  - 하지만 각 요소에 정해진 타입을 넣게 하려면 타입 추론이 아닌 타입 할당을 해줘야함.
  - 대괄호 안에 number, string이라고 적어주면 튜플 타입을 나타내주는 것임.
  - 여기서 push 기능은 되는데 이건 타입스크립트에서 오류를 잡지 못한다고함.
  - 대신, 배열 안에 있는 개수도 정확히 일치하는지 확인가능함.
  - 배열보다는 튜플을 사용하여 작업하는 데이터 타입과 입력 받는 데이터 타입을 더 명확하고 엄격하게 처리 할수 있음.

```typescript
// const person: {
//   name: string;
//   age: number;
// } = {
const person: {
  name: string;
  age: number;
  hobbies: string[];
  role: [number, string];
} = {
  name: "Maximilian",
  age: 30,
  hobbies: ["Sports", "Cooking"],
  role: [2, "author"],
};

// person.role.push('admin');
// person.role[1] = 10;

// person.role = [0, 'admin', 'user'];

let favoriteActivities: string[];
favoriteActivities = ["Sports"];

console.log(person.name);

for (const hobby of person.hobbies) {
  console.log(hobby.toUpperCase());
  // console.log(hobby.map()); // !!! ERROR !!!
}
```

## 열거형으로 작업하기

- enmu이라는 열거 타입을 통해서 읽을때는 사람이 읽을수 있는 라벨로 사용하는것이 있음.
- 자바스크립트에는 없는 기능인데, 중괄호 안에 식별자를 넣는 방식으로 사용됨.
- 이렇게 사용하면 if문이나 타입 할당에서도 사용할 수 있고, 편리함.

```typescript
enum Role {
  ADMIN = "ADMIN",
  READ_ONLY = 100,
  AUTHOR = "AUTHOR",
}

const person = {
  name: "Maximilian",
  age: 30,
  hobbies: ["Sports", "Cooking"],
  role: Role.ADMIN,
};

// person.role.push('admin');
// person.role[1] = 10;

// person.role = [0, 'admin', 'user'];

let favoriteActivities: string[];
favoriteActivities = ["Sports"];

console.log(person.name);

for (const hobby of person.hobbies) {
  console.log(hobby.toUpperCase());
  // console.log(hobby.map()); // !!! ERROR !!!
}

if (person.role === Role.AUTHOR) {
  console.log("is author");
}
```

## "Any" 타입

- 가장 유연한 타입
- 어떤 종류의 타입도 저장이 가능함.
- 굳이 필요하지 않는 경우에는 any를 사용하지 마세요~!

## 조합 타입

- 유니언 타입을 알아보자.
- 두가지 다른 종류의 값을 받을 수 있을때, 유니언 타입을 사용하면 타입스크립트에게 숫자나 문자열을 사용해도 된다고 하는 것임.
  - | 로 두개의 타입을 작성하면 됨. number | string
- 유니업 타입은 자주 필요한데, 매개변수를 유연하게 받을 수 있기 때문임.
- 이후에 typeof를 이용하여 string, number을 확인하여 사용하면 됨

```typescript
function combine(input1: number | string, input2: number | string) {
  let result;
  if (typeof input1 === "number" && typeof input2 === "number") {
    result = input1 + input2;
  } else {
    result = input1.toString() + input2.toString();
  }
  return result;
}

const combinedAges = combine(30, 26);
console.log(combinedAges);

const combinedNames = combine("Max", "Anna");
console.log(combinedNames);
```

## 리터럴 타입

- 리터럴 타입은 특정 변수나 매개변수가 어떤 타입이어야 하는지 정의하는 것이 아님.
- 숫자나 문자열이라고 하는게 아니라 정확히 어떤 값! 이어야하는지 정의 하는 것.
- 상수와 같이 딱 값이 정해져있는 값이 정확한 타입이라는 것.
- 문자열에서는 특정 문자만 나와야하게끔하여 오타를 확인 할 수도 있음.

```typescript
function combine(
  input1: number | string,
  input2: number | string,
  resultConversion: "as-number" | "as-text" // 리터럴 타입을 사용한 유니언타입
) {
  let result;
  if (
    (typeof input1 === "number" && typeof input2 === "number") ||
    resultConversion === "as-number"
  ) {
    result = +input1 + +input2;
  } else {
    result = input1.toString() + input2.toString();
  }
  return result;
  // if (resultConversion === 'as-number') {
  //   return +result;
  // } else {
  //   return result.toString();
  // }
}

const combinedAges = combine(30, 26, "as-number");
console.log(combinedAges);

const combinedStringAges = combine("30", "26", "as-number");
console.log(combinedStringAges);

const combinedNames = combine("Max", "Anna", "as-text");
console.log(combinedNames);
```

## 타입 알리어스 / 사용자 정의 타입

- 유니언 타입을 계속 쓰는건 번거로우니까 사용자 정의 타입을 만들어 사용하면 편하다.
- type 이라고 정의하여 사용하면 된다.

```typescript
type Combinable = number | string;
type ConversionDescriptor = "as-number" | "as-text";

function combine(
  input1: Combinable,
  input2: Combinable,
  resultConversion: ConversionDescriptor
) {
  let result;
  if (
    (typeof input1 === "number" && typeof input2 === "number") ||
    resultConversion === "as-number"
  ) {
    result = +input1 + +input2;
  } else {
    result = input1.toString() + input2.toString();
  }
  return result;
  // if (resultConversion === 'as-number') {
  //   return +result;
  // } else {
  //   return result.toString();
  // }
}

const combinedAges = combine(30, 26, "as-number");
console.log(combinedAges);

const combinedStringAges = combine("30", "26", "as-number");
console.log(combinedStringAges);

const combinedNames = combine("Max", "Anna", "as-text");
console.log(combinedNames);
```

## 함수 반환 타입 및 "무효"

- 함수에 반환 값도 정의할 수 있음. 함수 뒤에 : 타입 을 넣는 형식으로 할 수 있음.
- 추가적으로 변환하는 값이 없다면 void로 처리 하면됨.이는 작성을 안하는편임.
- 여기서 반화하는 값이 없는 함수를 로그로 나올 수 있게 하면 undefined가 나오는데 정의 할때는 undefined라고 적으면 안됨.
  - 정확한 이유를 설명하기는 어렵지만, C에서 리턴값이 없는 함수를 정의할때도 void를 사용함.
  - void는 진짜 보내는것 자체가 없다고 생각하면 되는데, 그러면 반환 타입을 undefined를 아예 사용하지 못하는가? 그건아님.
  - return; 으로 끝내면 사용할 수 있음. 왜? return으로 undefined을 보냈기 때문에 가능은 함.
  - 이러한 경우는 드물다고 강사님이 알려주니 알고만 있자.

```typescript
function add(n1: number, n2: number): number {
  return n1 + n2;
}
```

## 타입의 기능을 하는 함수

- 함수 자체가 타입이 될 수 있음.
- 변수 자체에 함수를 넣을 수도 있는데 이렇게 하면 any 타입이로 들어가지게 되어서 변경이 가능함.
- 그러면 변수에 Function이라고 타입을 정의 할 수 있음. -> 이것의 문제점은 다른 함수를 넣어버리면 동작을 못할 수 있음.
- 그렇기에 화살표 함수를 사용하여 함수 타입을 만들어 버리는 것임.
- `let combineValues : (a:number, b:number) => number` 형식으로 된 함수여야한다고 정의를 하는 것임.

## 함수 타입 및 콜백

- 콜백과 함수 타입은 거의 같은 방식으로 동작한다.
- 콜백 함수 타입을 정의합니다. `cb: (num: number) => void`
- 콜백 함수를 정의하면 좋은 장점은 무엇이 있을까요?
  - 함수 안에서 콜백을 전달하면 타입스크립트는 결과가 숫자라는 것을 추론할 수 있음.
  - 정의된 인수를 초과한다면 컴파일 단계에서 오류를 확인할 수 있음.

## 알수없는 타입

- unknown 타입이 존재함.
- 사용자가 무엇을 입력할지 모르는 상태이면 unknown 타입을 사용함.
- unknown 타입의 변수를 다른 타입으로 저장된 변수에 넣으려고 하면 오류가 발생함.
  - string과 같은 다른 타입에는 문자열또는 숫자 등 넣을 수 있는 unknown 타입과 다르게 하나의 값을 넣을 수 있기 때문이다.
- any는 타입스크립트에서 가장 유연한 타입이며 타입 확인 자체를 안함.
- unknown 타입의 값을 타입이 정해진 변수에 할당하기 위해서는 별도의 확인 작업이 생긴다는 점이 좋은 점이긴함.

## 절대 타입

- never 타입이 존재함.
- 함수에서 절대로 아무것도 반환하지 않는다는 뜻을 가짐.
