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