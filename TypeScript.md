## Install TypeScript
```
npm install -g typescript
```
## Compile TypeScript
```
tsc <filename>.ts
```
## Run TypeScript File
```
node <filename>.js
```
## ESLint TypeScript Dependencies
```
npm i @typescript-eslint/eslint-plugin --save-dev
npm install @typescript-eslint/parser --save-dev
npm install tsutils --save-dev
```
### Discriminated Unions
```
interface Circle {
    kind: 'circle';
    radius: number;
}

interface Rectangle { 
    kind: 'rectangle';
    width: number;
    height: number;
}

interface Square { 
    kind: 'square';
    side: number;
}

type Shape = Circle | Rectangle | Square;

function area(s: Shape): number {
    switch (s.kind) { 
        case 'circle':
            return Math.PI * s.radius ** 2;
        case 'rectangle':
            return s.width * s.height;
        default:
            return s.side * 2;
    }
}

window.alert(
    area({
        kind: 'circle'
        , radius: 2
    })
);

window.alert(
    area({
        kind: 'rectangle'
        , width: 2
        , height: 5
    })
);
```