### 배열 유형

```ts
let fruits: string[] = ['Apple', 'Orange', 'Banana'];
```

```ts
let fruits: Array<string> = ['Apple', 'Orange', 'Banana'];
```

```ts
let arr = [1, 3, 'Apple', 'Orange', 'Banana', true, false];
```

### 배열 선언 및 초기화
```ts
let fruits: Array<string>;
fruits = ['Apple', 'Orange', 'Banana']; 

let ids: Array<number>;
ids = [23, 34, 100, 124, 44]; 
```

### 다중 유형 배열
```ts
let values: (string | number)[] = ['Apple', 2, 'Orange', 3, 4, 'Banana']; 
// or 
let values: Array<string | number> = ['Apple', 2, 'Orange', 3, 4, 'Banana']; 
```

