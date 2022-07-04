## Narrowing (좁히기)

TypeScript는 Union Types 기능을 통해 여러 타입을 하나의 변수에 지정하는 것이 가능합니다. 예를 들어, 변수 또는 매개변수로 넘겨 받는 단일 값이 한 가지 이상의 타입이 될 수도 있는 경우에는 이 기능을 효과적으로 사용할 수 있습니다.
```ts
function push(data: string | number) {
   throw new Error("Not implemented yet!");
}
```
이 메서드는 string 또는 number를 매개변수로 넘겨 받아 data 값이 문자열일 때와 number일 때를 구분하여 코드를 구현해야 합니다.

```ts
function push(data: string | number) {
    if (data === "string") {
        return "string: " + data;
    }

    total += data;
    return "number: " + data;
}
```