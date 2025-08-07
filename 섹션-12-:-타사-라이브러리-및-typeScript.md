# 타사 라이브러리 및 typeScript

### 모듈 소개

- 이번 시간에는 서드 파티 라이브러리에 대해 알아볼 예정이다.
- 구체적으로 2가지 유형의 라이브러리를 살펴보고 타입 스크립트 프로젝트에서 이러한 라이브러리를 사용하는 것이 어떤 의미인지 알아봅시다.
  - 보편적인 자바스크립트 프로젝트에 사용할 수 있는 일반적인 라이브러리를 알아볼 것
  - 타입스크립트 전용 라이브러리도 몇 가지 알아볼 것.
- 이러한 라이브러리는 특정 기능의 유형을 활용하거나 기능을 포함시켜서 새롭게 활용할 수 있으므로 바닐라 자바스크립트로 빌드 할 수 없는 특정한 기능을 이용할 수 있다는 점이 차이점이다.

### TypeScript와 함께 JavaScript(!) 라이브러리 사용하기

- Lodash 유틸리티 라이브러리
  - Lodash나 jQuery, 어떤 자바스크립트 라이브러리를 사용하려 하시든 여기서는 라이브러리 운용의 기본적인 예시를 배울 겁니다.
  - 결재쪽에서 보니까 사용은 하고 있네? 메일도 보니까 쓰고는 있네?
- 처음에는 유틸리티에 대해 사용하는 설명인줄 알았는데 그게 아니였음.
- Lodash 를 설치하면 node 모듈에 js로만 만들어졌다는 것을 알 수 있음.

```typescript
import _ from "lodash";

console.log(_.shuffle([1, 2, 3]));
```

- 이를 사용하면 Lodash 모듈의 선언 파일을 찾을 수없다고 하고, 작동이 안됩니다.
- 이유는 패키지에 타입스크립트가 없기에 오류가 나는 것입니다.
- noEmitOnError를 false로 바꾼다. -> 컴파일 시 에러가 있을 경우 .js파일의 생성 여부를 설정할 수 있는 옵션
- 실행하면 결과도 나오지만 오류도 같이 출력된다.
- 이를 해결하기 위해서는 @types/loadsh 를 설치하면 됩니다!
  - 유명한 라이브러리는 @types 으로 타입스크립트로 연결될 수 있게 만들어져있다.
  - 실제 .d.ts 파일들이 있고, 선언 파일이라고 하며 실제 로직은 없다는 의미를 가진다고한다.
  - 실행할 로직은 없지만 라이브러리에 사용할 타입을 찾고 사용할 타입, 메서드를 호출할 때 반환할 타입 등을 정의한다.
  - 그냥 d.ts 파일을 직접 만들수도 있다고한다. -> 유명하지 않은 라이브러리라면 내가 직접 만들어야겠지? 싶다.
- 항상 @types 뒤에 패키지 이름이 붙고, 유명한 서드파티 라이브러리에는 기본적으로 이런 패키지가 있다. -> 제이쿼리도 있다고한다.
- 이렇게 타입스크립트와 바닐라 자바스크립트 라이브러리를 사용할 수 있다.

### "declare"를 "Last Resort(최후의 수단)"로 사용하기

- 타입 패키지가 없는 경우에는 declare를 이용하면 된다.
- 아래와 같이 index.html에 작성했다면 이는 js 작성된 코드이다.

```html
<script>
  var GLOBAL = "THIS IS SET";
</script>
```

- 이를 타입스크립트에서 사용하면 컴파일 오류가 발생한다.
- 이때 declare를 활용해서 어떤 타입인지 알려주게 하면 된다.

```typescript
declare var GLOBAL: any;

console.log(GLOBAL);
```

- 타입스크립트는 모르지만 개발자인 여러분은 알고 있는 패키지, 일반적으로 전역 변수를 타입스크립트에 알릴 수 있다.

### 필요한 타입 없음 : class-transformer

- class-transformer : 타입스크립트에 클래스를 정의하고, 서버에서 데이터를 받은 다음, 간편하고 편리한 메서드를 호출하면 자동으로 데이터를 오바른 모델로 변환해줌.

```typescript
class Product {
  title: string;
  price: number;

  constructor(t: string, p: number) {
    this.title = t;
    this.price = p;
  }

  getInformation() {
    return [this.title, `${this.price}`];
  }
}
```

- class-transformer을 안쓰는 경우

  - products를 반복문으로 불러와서 생성자를 하나씩 적용 시켜야한다.

  ```typescript
  import { Product } from "./prodcut.model";

  const products = [
    { title: "A Carpet", price: 29.99 },
    { title: "A Book", price: 10.99 },
  ];

  const loadedProducts = products.map((prod) => {
    return new Product(prod.title, prod.price);
  });

  for (const prod of loadedProducts) {
    console.log(prod.getInformation());
  }
  ```

- class-transformer을 사용하는 경우

  - plainToClass 메서드만을 이용해서 끝낼수 있다.
  - 첫번째 인수는 변환하려는 클래스, 두번째 인수는 변환하려는 데이터를 넣으면 된다.

  ```typescript
  import { Product } from "./prodcut.model";
  import { plainToClass } from "class-transformer";

  const products = [
    { title: "A Carpet", price: 29.99 },
    { title: "A Book", price: 10.99 },
  ];

  const loadedProducts = plainToClass(Product, products);

  for (const prod of loadedProducts) {
    console.log(prod.getInformation());
  }
  ```

### typeScript 수용: class-validator

- class-validator 패키지를 사용하면 클래스의 데코레이터를 이용해 유효성 검사 규칙을 추가할 수 있다.
- 데코레이터는 @ 이거 붙여서 사용하는거!
- 클래스를 인스턴스화 할 때 데코레이터를 이용하여 설정한 규칙의 유효성을 검사할 수 있다.
- 데코레이터를 사용하려면 tsconfig.json에서 experimentalDecorators를 true로 해줍니다.

```typescript
import { IsNotEmpty, IsNumber, IsPositive } from "class-validator";

class Product {
  @IsNotEmpty
  title: string;
  @IsNumber
  @IsPositive
  price: number;

  constructor(t: string, p: number) {
    this.title = t;
    this.price = p;
  }

  getInformation() {
    return [this.title, `${this.price}`];
  }
}
```

- 위와 같이 세팅하면 title은 빈 문자열이면 안되고, price는 숫자이며, 양수야한다는 뜻입니다.
- 이 패키지에서 validate를 가져온 다음, 데코레이터를 추가했던 클래스의 바로 그 인스턴스에서 실행해야 합니다.

  ```typescript
  import { Product } from "./prodcut.model";
  import { validate } from "class-validator";

  const newProd = new Product("", -5.99);
  validate(newProd).then((errers) => {
    if (errors.length > 0) {
      console.log("VALIDATION ERROR");
      console.log(errors);
    } else {
      console.log(newProd.getInformation());
    }
  });
  ```

  - 타입스크립트로 대규모 프로젝트를 만들고 있다면 꼭 아셔야 할 강력한 패키지라고 한다.
