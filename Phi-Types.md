Phi (ϕ) Types are a generalization of the concept of linear typing to permit more programmer customization.
Phi Types get their name from the Phi function in Static Single Assignment form.

### What is a Phi function in SSA?

Static Single Assignment form only allows variables to be assigned to once, hence the name.
When an assignment happens, a new variable version must be created to hold the value.
However, this causes a slight problem when dealing with branching conditionals such as an "if" expression.
When there are two or more code paths that hold a variables value, the different variable versions must be merged back into one.
To accomplish this, a phi function is used to logically merge variable versions.

Consider the following code.

```
let x = 5;

if condition {
   x = 4;
};
```

Rewriting this code in Static Single Assignment will give versions to each assignment.

```
let x#1 = 5;

if condition {
   x#2 = 4;
}

x#3 = ϕ(x#1, x#2);
```