Custom data types are important in LSTS programming.

### Records

Records can be declared with typed fields.

```
type A = A { a: U64, b: I64 };
```

### Tagged Unions

Unions can be declared with the bar `|` syntax to separate record cases.

```
type AB = A { a: U64, b: I64 } | B { c: F64 };
```

### Initialize a Record

Records can be initialized with similar syntax.

```
let f = A { a: 1, b: -2 };
```

### Destructuring a Record

Records can be destructured on the left-hand-side of an expression to match its shape or bind its fields.

```
let A { my_a = a } = f;
```

Destructuring can be fairly intricate.

```
match f {
   A { a: 1, my_b = b } => print(my_b);
   _ => print("Unexpected");
};
```