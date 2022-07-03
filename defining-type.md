# 타입 정의하기 (Defining Types)

TypeScript는 기본적으로 값 할당시 자동으로 타입을 추론하지만 명시적 타입이 필요한 경우 `interface`와 `type` 두 가지 방법을 제공 합니다.<br />
(참고: `interface`를 우선적으로 사용하고 특정 기능이 필요할 때 `type`을 사용해야 합니다)


객체의 형태를 명시적으로 나타내기 위해서는 `interface` 로 선언합니다.

```typescript
interface User {
  name: string;
  id: number;
}
```

이제 변수 선언 뒤에 `: TypeName`의 구문을 사용해 JavaScript 객체가 새로운 `interface`의 형태를 따르고 있음을 선언할 수 있습니다.

```typescript
interface User {
  name: string;
  id: number;
}
// ---cut---
const user: User = {
  name: "Hayes",
  id: 0,
};
```
해당 인터페이스에 맞지 않는 객체를 생성하면 TypeScript는 경고를 줍니다.

```typescript
// @errors: 2322
interface User {
  name: string;
  id: number;
}
const user: User = {
  username: "Hayes",
  id: 0,
};
```

JavaScript는 클래스와 객체 지향 프로그래밍을 지원하기 때문에, TypeScript 또한 동일합니다. 인터페이스는 클래스로도 선언할 수 있습니다.
```typescript
interface User {
  name: string;
  id: number;
}
class UserAccount {
  name: string;
  id: number;
  constructor(name: string, id: number) {
    this.name = name;
    this.id = id;
  }
}
const user: User = new UserAccount("Murphy", 1);
```

인터페이스는 함수에서 매개변수와 리턴 값을 명시하는데 사용되기도 합니다.
```typescript
// @noErrors
interface User {
  name: string;
  id: number;
}
// ---cut---
function getAdminUser(): User {
  //...
}
function deleteUser(user: User) {
  // ...
}
```

JavaScript에서 사용할 수 있는 원시 타입이 이미 있습니다. <br />
`boolean`, `bigint`, `null`, `number`, `string`, `symbol`, `object`와 `undefined`는 인터페이스에서 사용할 수 있습니다.<br />
TypeScript는 몇 가지를 추가해 목록을 확장합니다.<br />
`any` (무엇이든 허용합니다), <br />
`unknown` (무엇이든 허용하지만 타입을 좁혀서 사용해야 하는 의무가 있습니다), <br />
(참고: any와 unknown중 unknown을 사용하는것이 좀 더 안전한 방법입니다)<br />
<br />
`never` (리턴이 없거나 항상예외를 던지는 함수에 사용할 수 있습니다.) <br />
`void` (undefined를 리턴하거나 리턴 값이 없는 함수)<br />
(참고: never는 리턴 자체가 없는 것이고, void는 리턴이 있지만 값이 없는 것이므로 혼동하지 말아야합니다)

<br />
