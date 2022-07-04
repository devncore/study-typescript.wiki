## Narrowing (좁히기)

TypeScript는 Union Types 기능을 통해 여러 타입을 변수로 지정할 수가 있습니다. 예를 들어, 문자열이나 숫자를 매개변수로 넘겨 받는 메서드를 구현할 때 Union을 사용합니다.
```ts
function push(data: string | number) {
   throw new Error("Not implemented yet!");
}
```
이 메서드는 string 또는 number를 매개변수로 넘겨 받아 data 값이 문자열일 때와 number일 때를 구분하여 코드를 구현해야 합니다.