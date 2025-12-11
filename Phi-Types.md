Phi (ϕ) Types (also known as Flow Types or Affine/Linear Types) are an implementation of affine/linear typing to permit more programmer customization.
Phi Types get their name from the Phi function in Static Single Assignment form.

### What is an Affine/Linear Type?

An affine type is a type that can be used at most once, like a movie ticket.
You need a ticket to enter the movie, and they take your ticket when you enter.

A linear type is an affine type that *must* be used once, like a court summons.
You must appear before the court at the assigned date, or else the police get called on you.

In practice, affine typing is a constraint that is used to create "state-machine types" that can only be in one state or another, but not both.
Linear typing is a further constraint that creates a contract that must be fulfilled by the programmer to use, consume, or properly discard a resource.

### What is a Phi function in SSA?

Static Single Assignment form only allows variables to be assigned to once, hence the name.
When an assignment happens, a new variable version must be created to hold the value.
However, this causes a slight problem when dealing with branching conditionals such as "if" expressions.
When there are two or more code paths that hold a variable's value, the different variable versions must be merged back into one.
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

### What is a Phi Type?

SSA assignment creates new variables, which can also have new types.
LSTS provides a special `Phi` type which allows direct customization of new SSA types.

The special interactions of `Phi` types are limited to transitions and merges.
A `Phi` transition describes a change to a type signature during an SSA assignment.
A `Phi` merge describes the possible behaviors during Phi function application.

### What is an example of Phi Typing?

A phi type can be declared with the `phi` tag during type declaration.

```
type phi FileState = Open | Closed;
```

The `fclose` function is an example of a Phi transition that changes state from `FileState::Open` to `FileState::Closed`.

```
let fclose(file: File+Phi<FileState::Open,FileState::Closed>): U32;
```

When `fclose` is called, it changes the state of its first argument.

```
let fp = fopen("test.txt", "r");
# fp#0 : File + Phi<12345,FileState::Open>

fclose(fp);
# fp#1 : File + Phi<12345,FileState::Closed>
```

To compliment this behavior a programmer may also define the permissible merges of FileState.

```
let phi(left: FileState::Open, right: FileState::Open): FileState::Open;
let phi(left: FileState::Closed, right: FileState::Closed): FileState::Closed;
```

Now the programmer cannot create a state where a file may be open or closed but impossible to determine which.

Phi types can also be used during specialization. For example, a programmer can declare that open files should automatically be closed when they go out of scope.

```
let del(fp: File+Phi<FileState::Open>): Nil = fclose(fp);
```
