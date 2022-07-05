## Narrowing 유형 좁히기

TypeScript는 Union Types 기능을 통해 여러 유형을 하나의 매개변수로 지정할 수 있습니다. 예를 들어 width 형식을 문자열 또는 숫자로 넘겨 받아 픽셀(px) 또는 백분율 그리고 Auto 유형의 값으로 반환하는 함수 기능을 만드는데 효과적입니다.
```ts
function getWidth(width: string | number) {
    if (typeof width === "number") {
        return `${width}px`;
    }
    return width;
}
```

 먼저 width 변수가 숫자인 것을 확인하고 **px** 문자열을 조합하여 결과를 반환합니다.

```ts
if (typeof width === "number") {
    return `${width}px`;
}
```

만약 width 값이 "number" 유형이 아니라면 앞서 number 체크 확인을 통해 width 유형이 string이란 것을 **타입스크립트**으로부터 보장 받을 수 있습니다.
```
return width;
```

```ts
function push(data: string | number) {
    if (data === "string") {
        return "string: " + data;
    }

    total += data;
    return "number: " + data;
}
```