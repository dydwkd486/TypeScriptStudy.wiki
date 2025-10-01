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

```css
html {
  font-family: sans-serif;
}

body {
  margin: 0;
}
```

### Props으로 작업하기 & Props의 타입

- TodoList.tsx를 만들고 여기에 할일 리스트 컴포넌트를 저장 할 예정.
- App.tsx에서 할일을 관리할것이기에 App에 todos를 만들어 놓는다.
- TodoList에서 props를 통해서 값을 받아올 수 있다.
  - 이렇게 하면 props.items를 통해 접근 가능하다.
  - 문제는 아직 프로퍼티로 타입스크립트는 어떻게 들어오는지 모르는 상태이기에 이를 알려줘야한다.
- TodoList의 프로퍼티가 있다는 것을 타입스트립트에 알려줘야함.
  - interface를 통해서 만들어주고, 꺽쇠 괄호를 추가해서 사용할 프로퍼티 객체의 구조를 나타내는 객체를 추가하면 됨.
  - 이제 TodoList.tsx에서는 items라는 배열을 받고 있고, 그 안에는 id와 text라는 문자열을 가진 객체들이 존재해야 한다는 것을 알게됨.
-

```typescript
// TodoList.tsx
import React from "react";

interface TodoListProps {
  items: { id: string; text: string }[];
}
const TodoList: React.FC<TodoListProps> = (props) => {
  return (
    <ul>
      {props.items.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
};

export default TodoList;
```

```typescript
// App.tsx
import React from "react";
import TodoList from "./components/TodoList";

const App: React.FC = () => {
  const todos = [{ id: "t1", text: "finish the course" }];
  return (
    <div className="App">
      <TodoList items={todos} />
    </div>
  );
};

export default App;
```

### "ref"로 사용자 입력 받기

- NewTodo 컴포넌트를 만들어서 입력을 받고 이를 콘솔에 나오게 해보자.
- form은 submit 버튼을 누르면 todoSubmitHandler 함수가 실행된다.
- ref, 참조를 이용해서 폼 제출 시 사용자가 입력한 내용을 추출한다.
  - ref는 useRef 훅을 사용하여 생성하는데 타입스크립트에서 오류가 발생한다.
  - input 요소에 지정했기에 HTMLInputElement 타입을 넣어준다.
  - 이후 null 값을 가지게 한다. -> 이유는 컴포넌트는 코드가 실행될때 처음으로 렌더링되기 때문이다.
- ref를 사용하면 current를 입력하는데 타입스크립트에서 오류가 나온다 왜냐면 null을 처음사용해서 current를 찾을 수 없기때문이다.
  - 이를 위해서 !를 추가해서 null이 아니라는 것으로 설정한다.

```typescript
import React, { useRef } from "react";

const Newtodo: React.FC = () => {
  const textInputRef = useRef<HTMLInputElement>(null);
  const todoSubmitHandler = (event: React.FormEvent) => {
    event.preventDefault();
    const enteredText = textInputRef.current!.value; // !는 null이 아님을 확신한다는 의미
    console.log(enteredText);
  };
  return (
    <form onSubmit={todoSubmitHandler}>
      <div>
        <label htmlFor="todo-text">Todo Text</label>
        <input type="text" id="todo-text" ref={textInputRef} />
      </div>
      <button type="submit">ADD TODO</button>
    </form>
  );
};
export default Newtodo;
```

### cross-Component 커뮤니케이션

- 이제 App컴포넌트로 값을 전달 시켜 봅시다.
- 여기로 보내는 이유는 NewTodo와 TodoList 컴포넌트가 다 App에 있기 때문.
- App 컴포넌트에 todoAddHandler을 만들어서 값을 받을 수 있게 해준다.
- NewTodo컴포넌트에서 newTodoProps 인터페이스를 정의해준다.
- 이 인터페이스를 NewTodo 컴포넌트에 적용시켜준다.
- 그리고 props.onAddTodo를 호출하면서 값을 넘겨준다

```typescript
import React, { useRef } from "react";

type newTodoProps = {
  onAddTodo: (text: string) => void;
};

const Newtodo: React.FC<newTodoProps> = (props) => {
  const textInputRef = useRef<HTMLInputElement>(null);
  const todoSubmitHandler = (event: React.FormEvent) => {
    event.preventDefault();
    const enteredText = textInputRef.current!.value; // !는 null이 아님을 확신한다는 의미
    props.onAddTodo(enteredText);
  };
  return (
    <form onSubmit={todoSubmitHandler}>
      <div>
        <label htmlFor="todo-text">Todo Text</label>
        <input type="text" id="todo-text" ref={textInputRef} />
      </div>
      <button type="submit">ADD TODO</button>
    </form>
  );
};
export default Newtodo;
```

```typescript
import React from "react";
import TodoList from "./components/TodoList";
import Newtodo from "./components/NewTodo";

const App: React.FC = () => {
  const todos = [{ id: "t1", text: "finish the course" }];

  const todoAddHandler = (text: string) => {
    console.log(text);
  };

  return (
    <div className="App">
      <Newtodo onAddTodo={todoAddHandler} />
      <TodoList items={todos} />
    </div>
  );
};

export default App;
```

### 상태 및 타입 작업하기

- useState를 통해서 상태관리를 하면 된다.
- 타입스크립트에 값을 위해서 Todo 모델을 만들었고, id, text를 가지고 있게 하였다.
- todoAddHandler이 실행되면 값이 추가 되게 하면 끝이 된다.
- 이상태로 실행해서 결과를 뽑아보면 하나의 리스트만 나오게 된다.

```

export type Todo = {
  id: string;
  text: string;
}


  const [todos,setTodos] = useState<Todo[]>([]);

  const todoAddHandler = (text:string) =>{
    setTodos([{id:Math.random().toString(),text:text}])
  }

```

### 더나은 상태 관리하기

- 아래와 같이 이전 값을 가지고 와서 새 상태로 반환하는 방법을 사용하면 기존 데이터를 유지한 채 새로운 데이터를 추가할 수 있다.

```
  const todoAddHandler = (text:string) =>{
    setTodos(prevTodos => [...prevTodos,{id:Math.random().toString(),text:text}])
  }


```

### 더많은 Props 및 상태 작업

- 이제 각 Todolist에 삭제 버튼을 만들어보자
- App에서 삭제할수있는 함수를 만들어주고 Id를 통해서 몇번째 녀석이 삭제 된지 확인하고 제외 시켜 주면 된다.
- TodoListProps에 onDeleteTodo라는 함수를 추가해서 id 값을 App으로 옮긴다.
- TodoList에서 props.onDeleteTodo.bind(null,todo.id)를 이용하여 클릭했을때 해당 아이디값을 넘겨주는 방식으로 처리한다.
-

```
import React, { useState } from 'react';
import TodoList from './components/TodoList'
import Newtodo from './components/NewTodo';
import { Todo } from './todo.model';

const App: React.FC = () => {
  const [todos,setTodos] = useState<Todo[]>([]);

  const todoAddHandler = (text:string) =>{
    setTodos(prevTodos => [...prevTodos,{id:Math.random().toString(),text:text}])
  }

  const todoDeleteHandler = (todoId:string) => {
    setTodos(prevTodos => prevTodos.filter(todo => todo.id !== todoId))
  }


  return <div className='App'>
    <Newtodo onAddTodo ={todoAddHandler}/>
    <TodoList items={todos} onDeleteTodo={todoDeleteHandler}/>
  </div>
}

export default App;

```

```
import React from "react";

interface TodoListProps {
    items :{id:string, text:string}[];
    onDeleteTodo:(id:string) => void;
}
const TodoList: React.FC<TodoListProps> = props => {
    return (
        <ul>
            {props.items.map(todo => (
                <li key={todo.id}>
                    <span>{todo.text}</span>
                    <button onClick={props.onDeleteTodo.bind(null,todo.id)}>DELETE</button>
                </li>
            ))}
        </ul>
    )
}

export default TodoList;
```

### 리덕스는 또 설치하고 해야해서 패스...
