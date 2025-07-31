### 모듈 소개

- 웹팩은 무엇인지 배워보고, 웹팩을 사용해 프로젝트를 설정하고 유리한 장점만을 누릴 것
- 웹팩을 이용하면 여러 파일로 코드를 분할해서 작성해도 불리한 점이 없어짐.

### webpack이란 무엇이며 왜 필요한가?

- 작업한 프로젝트를 ES6 모듈로 임포트로 여러개 파일로 분할하고 실제 프로젝트로 구축해보자.
- 프로젝트를 열고 브라우저 개발 도구에서 네트워크 탭을 보면 http 요청이 많은 것을 볼 수 있다.
- 특히 http 요청은 처리하는데 시간이 어느정도 소요되고 파일 다운 받는데도 시간이 걸림.
- 이 요청의 양을 줄일 수 있는 방법으로는 웹팩이 있다.
- 웹팩은 파일을 다 같이 번들링하는 도구. -> 빌드 오케스트레이션 도구 라고도 할 수 있음.
- 코드 번들링으로 여러개의 파일로 코드를 분할해서 HTTP 요청을 불이도록 도와주는 도구!!
- 다른 기능으로는 코드를 최적화해서 빌드 단계, 빌드 도구를 더 추가하도록 도와줌.

- 그러면 웹팩과 비교하기 위해서 일반적인 설정 방법으로 이야기 해드리겠습니다.

  - 먼저 다양한 ts 파일을 존재하고 임포트 하면 기존과 똑같이 http 요청이 많아서 문제는 계속 있을겁니다.
  - 또한 코드 최적화가 이루어지지 않아서 용량이 생각보다 클것입니다.
  - 마지막으로 외부에 존재하는 라이트 서버를 별도로 설치 해야하는 패키지입니다.

- 이제 웹팩을 사용한다면?
  - 코드 번들링이 임포트를 줄여준다.
  - 코드를 짧게 줄여 최적화해주며 적은 코드로 배포하고 사용자들이 다운로드할 코드도 줄어든다.
  - 빌드 단계도 쉽게 추가할 수 있다.

### 웹책 설치하기 & 중요 종속성

- 이미 패키기 파일은 존재함.
- package.json 파일이 있고, npm을 사용해 프로젝트에 종속성(서드 파티 라이브러리)을 더 설치할 수 있음.
- 서드 파티 라이브러리는 코드에서 사용하는 특정 기능을 제공하는 게 아니라 프로젝트, 워크플로, 구성을 설정하는 것을 도와주고 효율적인 개발을 돕는것을 서드 파티 라이브러리라고 한다.
- 'npm install –save-dev'로 개발용 종속성이라는 점을 명시합니다
- 'npm install –save-dev webpack webpack -cli webpack-dev-server typescript ts-loader' 이렇게 해서 여러개의 패키지를 준비한다.
- 각각의 패키지는 무엇이고 뭘 수행하는지 이야기 해주겠습니다.
  - webpack
    - 전체 설정의 핵심
    - 코드 번들링을 위한 특정 기능 플러그인과 코드 변환을 돕는 도구
    - 코드 변환 부분이 중요하기때문!!
    - 웹팩이 타입스크립트 코드를 자바 스크립트로 변환한 다음 번들링한 자바스크립트 파일을 내놓으면다면 더 좋음. 이게 웹팩은 다 가능!
  - webpack -cli
    - 웹팩의 명령을 프로젝트에서 실행하는것
  - webpack-dev-server
    - 빌트인 개발 서버를 마련하고 내부에서 웹팩을 가동하여 파일의 변경 내역을 감시하고 자동적으로 웹팩을 트리거하여 무언가 변경되면 다시 컴파일해서 페이지도 제공해주는 패키지!
  - 'ts-loader'는 웹팩과 함께 기능하는 패키지
    - 웹팩에게 코드 타입을 자바스크립트로 변환하는 방법을 알려주는 패키기

### 입력 & 출력 구성 추가하기

- 패키지 세팅은 끝났고 ts 세팅을 해봅시다.
- tsconfig.json에서 target을 es5 또는 es6로 설정합니다.
- 지원 브라우저에 따라 설정이 달라진다고 합니다.
- 그리고 outDir를 확인해서 원하는 디렉터리에 컴파일 하고 싶다면 변경해도 됩니다. 현재 './dist'로 해놓았습니다.
- 웹팩이 대신하기에 rootDir은 이제 필요 없어집니다.
- 'webpack.config.js'파일을 만들게요 -> 이름은 이런 방식으로 지정해야한다고 합니다. 나중에 웹팩이 프로젝트 작업 방법을 전달할 때 자동적으로 찾게 되는 파일이기 때문이고, 잘 구성해놔야 웹팩이 제대로 동작 한다고합니다.

  - 자바스크립트를 사용하고 nodeJS기능을 사용합니다.
  - 먼저 nodeJs 익스포트 구문을 사용하고 자바 스크립트 객체를 내보냅니다.

  ```
  module.exports = {};
  ```

  - 이제 웹팩에게 몇가지 정보가 필요합니다.

    - 전체 프로젝트가 시작되는 파일이 뭔지 알기 위해서 엔트리 포인트가 어딘지 알아야합니다. 저희는 app.ts파일이기에 이 파일이 가장 먼저 실행되어야합니다.
      - 엔트리 포인트를 기점으로 임포트 된 파일들을 확인하고 또 그 파일들의 임포트된 파일들을 확인하면서 전부를 파악합니다.
      - 이후에 파일 콘텐프를 쭉 확인하고 나서 TS 로더 패키지의 도움을 받아 컴파일이 됩니다.
      - 웹팩이 제대로 동작하기 위해서 임포트에 있는 js 확장자를 제거해줍니다. -> ES모듈 기능에 내장된 네이티브 브라우저를 사용하기 전에는 이게 필요했음.
    - 이후에 output을 추가합니다.
    - 이는 단일화 된 자바스크립트 파일과 출력될 위치를 작성해야합니다.
    - 단일화 된 파일은 frilname으로 작성하고, path를 통해 위치를 지정합니다.
      - path에서 원하는 위치는 절대 경로이므로 그걸 구축하려면 require('path') 키워드를 써서 경로 모듈을 가져옵니다.
      - path.resolve를 통해서 절대 경로를 구축하도록 도와줍니다.

    ```
    const path = require('path');

    module.exports = {
     entry: './src/app.ts',
     output: {
       filename: 'bundle.js',
       path: path.resolve(__dirname, 'dist')
     }
    };
    ```

- 아직 웹팩에서 타입 스크립트 파일을 가지고 뭘 할지 전달하지 않은 상태입니다. 다음시간에는 타입스크립트 파일을 자바스크립트로 변환하는 추가 기능을 배워보겠습니다.

### ts-loader 패키지로 typeScript 지원 추가하기

- 타입 스크립트 파일로 무엇을 할지 알려주기 위해서는 구성객체에 새 엔트리를 추가해야합니다.
- module 프로퍼티를 만들고 이 모듈이 웹팩에게 찾는 파일로 뭘 해야하는지 알려준다.
  - rules 배열을 추가해서 웹팩에게 모든 파일에 적용할 수 있는 다양한 규칙을 설정할 수 있습니다.
  - 우리는 로더가 필요하니 ts-loader를 웹팩에게 타입스크립트 파일을 다루는 방법을 알려줍시다.
  - test 프로퍼티를 작성하는데, 이는 웹팩이 파일을 찾을때마다 규칙이 적용되는 파일인지 확인하는 작업을 수행합니다.
  - test는 정규식으로 작성하고, 저희는 .ts로 끝나는 파일 전부 규칙에 적용시킬 예정입니다.
  - 이후 use 프로퍼티를 사용하고 ts-loader를 작성합니다. 이렇게 하면 웹책에게 찾은 파일은 전부 다 타입 스크립트 로더로 처리해야한다고 전달합니다.
  - exclude를 통해서 웹팩이 노드 모듈에서는 찾지 못하게 합니다.
- 다음으로 resolve 키워드를 사용해서 찾아낸 임포트에 어떤 파일 확장자를 추가할지 전달합니다.

  - 웹책은 기본적으로 .js 파일을 찾는다고 했습니다.
  - extensions 프로퍼티를 넣어서 .ts 파일도 찾을 수 있게 전달합니다.
  - 웹팩이 기본적으로 이러한 파일을 찾게 되고, 다같이 임포트할 때, 이 확장자가 들어간 파일을 번들링합니다.

  ```
  const path = require('path');

  module.exports = {
    entry: './src/app.ts',
    output: {
      filename: 'bundle.js',
      path: path.resolve(__dirname, 'dist')
    },
    module: {
      rules: [
        {
          test:/\.ts$/,
          use:'ts-loader',
          exclude:/node_modules/,
        }
      ]
    },
    resolve:{
      extensions: ['.ts','.js'],
    }
  };
  ```

- 잠시 tsconfig.tson으로 갑시다.
  - 코드 디버딩할때 도움이 되고 웹페이지 지원이 가능하에 sourceMap을 true로 설정합니다.
- 'webpack.config.js'파일로 다시 돌아옵니다.
  - output 프로퍼티 아래에 devtool 프로퍼티를 추가합니다.
  - 웹팩에게 추출해야하는 소스 맵이 생성 될것이라고 알려주고, 웹팩이 제대로 번들을 구현하로고 구성하여 번들링이 완료 될때 탁월한 개발 경험을 제공해주기 위해서 'inline-source-map'을 입력합니다.

```
const path = require('path');

module.exports = {
  entry: './src/app.ts',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist')
  },
  devtool:'inline-source-map',
  module: {
    rules: [
      {
        test:/\.ts$/,
        use:'ts-loader',
        exclude:/node_modules/,
      }
    ]
  },
  resolve:{
    extensions: ['.ts','.js'],
  }
};
```

- 세팅은 완료 되었고, 웹팩을 사용해 봅시다.
  - 가장 쉬운 방법으로는 package.js의 scripts에 build를 추가하는 겁니다.
  - build에는 webpack을 입력하면됩니다.
  - 실행은 npm run build로 하면 됩니다.
  - 하지만 나는 이상태로 하면 안되었다.

```
ERROR in C:\Users\SDS\Desktop\study\typescript_study\webpack-01-basic-setup\node_modules\@types\node\test.d.ts
[tsl] ERROR in C:\Users\SDS\Desktop\study\typescript_study\webpack-01-basic-setup\node_modules\@types\node\test.d.ts(1739,43)
      TS1005: ',' expected.
```

- 처음 발견된 버그.
- typescript 버전이 너무 낮다고함.
- "typescript": "^3.7.2", -> "typescript": "^4.9.4", 로 변경

```
Module build failed (from ./node_modules/ts-loader/index.js):
Error: Debug Failure. False expression: Non-string value passed to `ts.resolveTypeReferenceDirective`, likely by a wrapping package working with an outdated `resolveTypeReferenceDirectives` signature. This is probably not a problem in TS itself.
```

- 다음으로는 ts-loader와 호환이 안되나봄.
-     "ts-loader": "^8.4.0",으로 버전을 높임.

```
[tsl] ERROR
      TS2688: Cannot find type definition file for 'minimatch'.
```

- 이번에는 minimatch 관련해서 뜨던데 찾아보니 compilerOptions에 "types": ["node"]를 추가하면 된다고해서 추가함.
- 이렇게 해서 해결됨..

- index.html 에서 dist/bundle.js로 변경하고 npm start를 하면 잘 실행되는 것을 볼 수 있음.
- 이렇게 해서 겨밸 파일들이 아니라 단일화된 파일이 나오고 불필요한 http 요청도 방지하게 됩니다.
- 소스탭에서 코드를 디버깅하고 싶으면 웹팩을 참조하면 됩니다.
- 다음에는 웹페이지 개발 서버를 포함 시켜서 프로덕션용과 개발용 워크 플로를 마련해 봅시다!

### 설정 완료하기 & webpack-dev-server 추가하기

- webpack-dev-server를 사용하지 않고 있는데 사용법은 간단하다.
- package.json에서 scripts-start에 lite-server를 webpack-dev-server로 변경하기만 하면 된다고 한다.

```
× ｢wds｣: webpack Dev Server Invalid Options

options should NOT have additional properties

```

- 하지만 난 또 안된다.

```
    "webpack-cli": "^4.10.0",
    "webpack-dev-server": "^4.15.1"
```

- 이렇게 버전을 올리니 실행이 된다! 개꿀!
- 이제 몇가지 세팅을 해야한다.
  - webpack.config.js 파일로 갑니다, 거기서 output 아래에 publicPath 키워드를 추가하고 이걸 'dist'로 설정합니다.
  - webpack-dev-server는 index.html를 제공하고 있습니다. 그래서 스크립트를 실행할 때 동인한 폴더를 올바르게 찾아내야합니다. dist폴더를 연관짓지 못하므로 publicPath를 지정해서 에셋을 어디서 찾아야할지 알려주는 것입니다.
  - 개발모드에 또 다른 설정을 적용해 봅시다.
  - mode: 'development' 를 입력하면, 웹팩에게 개발을 위해 빌드한다고 전달하면 웹팩이 최적화를 줄여서 개발 경험을 개선하고, 디버깅을 수월하게 도우면서도 의미 있는 오류 메시지를 전달하게 됩니다.
- 이렇게 해서 개발 워크 플로를 마치고 프로덕션 단계에서 워크 플로를 살짝 조정해서 다르게 출력해 봅시다!

### 생산 워크 플로 추가하기

- 마지막으로 프로덕션 차례는 서버에 업로드할 코드를 준비하면, 서버에서 최종 사용자에게 코드가 제공하게 됩니다.
- 이때는 다른 워크플로를 준비하는게 알맞다고 합니다.
- 그래서 새로 webpack.config.prod.js 파일을 만듭니다. 이렇게 지으면 웹팩에서 기본적으로 파일을 찾도록 만들겁니다.
- webpack.config.js의 내용을 복사 붙여놓기하고 mode를 production으로 수정합니다. -> 이렇게 하면 웹팩에게 코드 최적화, 최소화등을 지시할 수 있다.
- webpack-dev-server에서만 사용하니까 publicPath는 지워도 됩니다.
- 소스맵도 생성하지 않아도 됨. 불필요하기때문에 devtool:'none'으로 바꾼다.
- 이제 추가 확장 기능인 plugins를 추가합니다.
  - 웹팩 워크플로에 추가하면 기본적으로 전체 출력, 전체 프로젝트에 적용됩니다.
    -plugins은 전반적인 워크플로에 적용이 됩니다.
- 이를 위해서 먼저 dist 폴더에 새로 출력을 작성하기 전에 안에 있는 모든 내용을 삭제합니다.
  - npm install --save-dev clean-webpack-plugin
  - 이 패키지가 프로젝트를 다시 빌드할때마다 dist 폴더의 내용을 깨끗이 정리해야합니다.
    - const CleanPlugin = require('clean-webpack-plugin'); 을 추가하고 plugins에 new CleanPlugin.CleanWebpackPlugin()을 넣어서 인스턴스화 합니다.
  - 이렇게 하면 웹팩에게 출력 폴더에 무언가를 작성하기 전에! 안에 있는 내용물을 모두 제거해달라고 전달할 수 있습니다.
- 그러면 이제 빌드를 해봐야겠죠?
  - package.json으로 넘어갑니다, 여기서 'build' 스크립트를 고칠게요
    - 'webpack –config webpack.config.prod.js' 이렇게 수정합니다.
  - 빌드하고 기다리면 bundle.js 파일이 나오고, 프로덕션용으로 빌드한 최적화된 코드가 보입니다.
  - 이것과 index.html, app.css파일을 서버에 얹어서 배포하면 됩니다.

이렇게 하면 간단한 웹팩에 대해서 배우게 되었습니다.
