## 매개변수 타입 표기
```ts
// 타입스크립트
function write(text: string) {
    console.log("write: " + text);
}

// 일반 자바스크립트
function write(text) {
    console.log("write: " + text);
}
```

### 자바스크립트에서는 OK, 타입스크립트 Error

```ts
// 에러
write(2022);

// 오케이
write("Hello");
```