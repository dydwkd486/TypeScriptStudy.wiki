### React + TypeScript 프로젝트 설정하기

- 타입스크립트로 리액트 앱을 빌드하려면 먼저 프로젝트 설정이 필요
- 간단하게 create React App과 타입스크립트로 새 프로젝트를 방법이 있음.
  - npx create-react-app my-app --template typescript
- 설치후에 우리가 사용할 방법에 맞춰서 몇가지 작업을 진행한다.
  - app.tsx의 div안에 있는 내용을 삭제
  - App.css 임포트를 삭제하고 App.css 파일, App.test.tsx 파일을 삭제
  - logo.svg와 serviceWorker.ts 파일도 삭제
  - index.tsx에서 serviceWorker 임포트도 삭제
  - index.css는 아래와 같이 변경

```
html {
  font-family: sans-serif;
}

body {
  margin: 0;
}

```
###


```
// App.tsx
import React from 'react';
import TodoList from './components/TodoList'

const App: React.FC = () => {
  const todos = [{id:'t1', text:'finish the course'}]
  return <div className='App'>
    <TodoList items={todos} />
  </div>
}

export default App;

```

```
// TodoList.tsx
import React from "react";

interface TodoListProps {
    items :{id:string, text:string}[];
}
const TodoList: React.FC<TodoListProps> = props => {
    return (
        <ul>
            {props.items.map(todo => (
                <li key={todo.id}>{todo.text}</li>
            ))}
        </ul>
    )
}

export default TodoList;
```