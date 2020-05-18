Command Block Language (CBL)
============================

CBL is a high level programming language with similarities to C++.
It has special syntax to make common tasks easier to write.

CBL is designed so the end user never has to write commands directly, the compiler is smart enough to figure out how to take an expression and generate a sequence of commands to implement it.

# API

See the [[CBL API]] page for the API documentation.

# Concepts and Demos

Perhaps a good way to introduce CBL is with some examples to demonstrate the various features.

## Basics

A simple function is defined like so:

```cpp
void main() {
}
```

This creates an empty file `main.mcfunction` in the datapack.

Lets do something a bit more interesting.

```cpp
int add(int a, int b) {
    return a + b;
}
```

This function takes two integer parameters, sums them, then returns the result.
The mechanics for how parameters and return variables are handled is described in [[Command IR]].

Now lets declare some variables and call `add`.

```cpp
int add(int a, int b) {
    return a + b;
}

void main() {
   int i = 2;
   int j = 3;

   int k = add(i, j); 
}
```

What if we wanted to share the result in a global variable? Just define the variable at the global scope:

```cpp
int add(int a, int b) {
    return a + b;
}

int k;

void main() {
    k = add(2, 3);
}
```

CBL has support for arrays. Here we create an `int` array of length 4, store some numbers in it and sum up the total:

```cpp
void main() {
    int arr[4];
    int i;

    for (i = 0; i < 4; i++) {
        arr[i] = i * 2;
    }
    
    int sum = 0;
    for (i = 0; i < 4; i++) {
        sum += arr[i];
    }
}
```

There are two "modes" of parameter passing: pass by value and pass by reference.

Passing by reference allows the original variable to be mutated after calling a function. For example

```cpp
void changeMe(int &x) {
    x = x * 2;
}

void main() {
    int value = 10;
    changeMe(value);
    // value is now 20
}
```

## Types

So far, we've just been dealing with the `int` type, but what about more complex types?

The `type` declaration allows defining custom structured types:

```cpp
type MyType {
    int x;
    int y;
}
```

`MyType` is a type consisting of two integers `x` and `y`. It can be passed into functions just like any other type.

```cpp
int sum(MyType mt) {
    return mt.x + mt.y;
}
```

Note that by default, parameter passing is by-value, so the following will *not* mutate `myVar`:

```cpp
void changeX(MyType mt, int x) {
    mt.x = x;
}

void main() {
    MyType myVar;
    changeX(myVar, 10);
}
```

`changeX` needs `mt` to be pass-by-reference:

```cpp
void changeX(MyType &mt, int x) {
    mt.x = x;
}
```

Types aren't limited to just storing data. Functions can be bundled too, OOP style.

```cpp
type MyType {
    int x;
    int y;
    void changeX(int x) {
        this.x = x;
    }
}

void main() {
    MyType myVar;
    myVar.changeX(5);
}
```

Now there exists a `this` variable which implictly references the current instanciation of `MyType`.
Internally, the `changeX` function is rewritten to be just like the earlier example, passing `MyType` by reference: `void changeX(MyType &this, int x)`.

Want to define `changeX` outside of the type declaration?

```cpp
type MyType {
    int x;
    int y;
    void changeX(int x);
}

void main() {
    MyType myVar;
    myVar.changeX(5);
}

void MyType::changeX(int x) {
    this.x = x;
}
```

The function body for `changeX` needn't be defined prior to `main()` using it, only a declaration is needed.

If `changeX` is never defined, it is exported as an unresolved symbol. Trying to run the linker will fail due to an unresolved symbol. The implementation of `changeX` could be defined in a separate file, passing the other file to the linker will resolve the symbol.

### Type constructors

So far, we've been using the implicitly defined default constructor. However, perhaps we want to control object construction.

```cpp
type MyType {
    int x;
    int y;
    constructor() {
        this.x = 1;
        this.y = 1;
    }
    void changeX(int x);
}
```

Note that the way this constructor is defined, `x` and `y` are first default-constructed, then copy-assigned a new value. To call the `int` copy-constructor directly, the following syntax is used:

```cpp
type MyType {
    int x;
    int y;
    constructor(): x(1), y(1) {
    }
    void changeX(int x);
}
```

Perhaps `MyType` requires a parameter to it's constructor:

```cpp
type MyType {
    int x;
    int y;
    constructor(int valueForX): x(valueForX), y(1) {
    }
    void changeX(int x);
}
```

Without a default constructor (one that takes no arguments), it is not possible to create an instance of `MyType` without passing `valueForX`.

```cpp
void main() {
    MyType mt; // Error, valueForX not given
    MyType mt(2); // This is fine
}
```

By default, types have a copy-constructor: a constructor which takes the type as input and copies to itself.

```cpp
type MyType {
    int x;
    int y;
    // This constructor is added automatically if a user-defined copy-constructor does not exist.
    constructor(MyType other) {
        this.x = other.x;
        this.y = other.y;
    }
}
```

### Function parameter matching

It is possible to create function overloads that differ by parameters only:

```cpp
type MyType {
    int x;
    int y;
    void setValue(int value) {
        this.x = this.y = value;
    }
    void setValue(int x, int y) {
        this.x = x;
        this.y = y;
    }
}

void main() {
    MyType mt;
    mt.setValue(2); // calls the first setValue
    mt.setValue(1, 2); // calls the second setValue
}
```

When calling `setValue`, all functions named `setValue` on `MyType` are considered candidates.
Functions with a different number of parameters than the given arguments are quickly discarded.
Then, if a function matching the argument types exactly is found, that becomes the nominated function.
Otherwise, for each remaining candidate, the input arguments are taken in turn to be coerced to the correct type. If an argument cannot be coerced, the candidate is dropped and the next one is considered. An error is thrown if no successful candidates are found.

Type coercion is very basic at the moment. `int` and `decimal` can be coerced to each other, and a type can be coerced to any of its parent types (if it has a parent).

### Operator overloading

It is possible to define operations on types that use the built-in operator symbols:

```cpp
type MyType {
    int x;
    int y;
    constructor () {}
    constructor(int x, int y): x(x), y(y) {}
    MyType operator +(int scalar) {
        return MyType(this.x + scalar, this.y + scalar);
    }
}

void main() {
    MyType t1;
    MyType t2 = t1 + 10;
}
```

If multiple overloads of the same operator are declared, overload resolution is the same as ordinary function calls.

### Generic Types

CBL supports generic typing, similar to `template` in C++.

```cpp
type Vec2<T> {

    T x;
    T y;
    
    void add(T scalar) {
        this.x += scalar;
        this.y += scalar;
    }
}

void main() {
    Vec2<int> intVec;
    Vec2<decimal> decVec;
    
    intVec.add(2);
    decVec.add(2.0);
}
```

`Vec2<T>` is a generic type. `T` may refer to any type. `Vec2<int>` instanciates `Vec2<T>` with type `int`.
The code in `Vec2<T>` is quite literally copied, replacing `T` with `int` (once only). (Implementation detail: `T` is not replaced, rather, it becomes an alias for `int` during the copy operation).

### Type Hierarchy

It is possible to "extend" other types by setting a parent type, like so:

```cpp
type Base {
    int a;
    void doSomething();
}

type Derrived : Base {
    int b;
    void doOtherThing();
}
```

Note that it is not possible to override functions from parent types i.e. `Derrived` cannot override `doSomething()`. This is because dynamic dispatch would be required (using a lookup table at runtime) which has not been implemented.

# Syntax

## Statements

### If statement

Grammar:
```
"if" "(" expression ")" statement ["else" statement]
```

Example:
```cpp
if (some_condition) {
    // Condition is true
} else {
    // Condition is false
}
```

`some_condition` must reduce to a numerical variable in Command IR. A non-zero value executes the true block, otherwise a zero value will result in execution of the false block.

### While statement

Grammar:
```
"while" "(" expression ")" statement
```

Example:
```cpp
while (condition_holds()) {
    // Loop body
}
```

Evaluates the condition expression using the same semantic as the `if` statement.

The while statement body is executed in a loop until the condition returns a zero value. The condition is evaluated every loop iteration before the body is executed.

### Do while statement

Grammar:
```
"do" statement "while" "(" expression ")" ";"
```

The same as the `while` statement except the condition is evaluated at the end of the body (i.e. at least one execution of the body occurs).

### For statement

Grammar:
```
"for" "(" expression? ";" expression? ";" expression? ")" statement
```

Example:

```cpp
for (i = 0; i < 10; i++) {
    // Loop body
}
```

Similar to the while loop, but allows an optional initialization and post-body expression.

The first expression in the triplet is evaluated once only, before anything else. The second
expression is the condition, it is evaluated every loop iteration and must return a non-zero
value for the loop to continue. The last expression is evaluated after the loop body is evaluated.

Any expression in the triplet can be omitted. An omission of the condition will cause an infinite loop
unless a `break` statement exists in the loop body.

### For in statement

Grammar:
```
"for" "(" IDENT "in" expression ")" statement
```

Example:

```cpp
for (entity in Game.entities) {
    // Loop body
}
```

Iterates over an iterable expression. Currently the only allowable iterable are instances of `EntityCollection`.
In this case, each entity in the collection is set to the `entity` identifier in turn. The loop body executes with the ability to reference the current entity.

This example generates an `/execute` command: `execute as @e run {loop body}`

### At statement

Grammar:
```
"at" "(" expression ")" statement
```

Example:
```cpp
at (sender.pos + (0.0, 1.0, 0.0)) {
    // Body
}
```

Evaluates the body of the statement "at" the given entity position. The notion of being "at" a position is a feature
of Minecraft's commands which determines the in-game position in which relative coordinates (among other things) are relative to. The position is implicitly available during execution.

The expression must evaluate to a value of type `Entity` or `RuntimeEntityPos`. `RuntimeEntityPos` is an implicit type that exists when the `.pos` attribute of an entity is referenced.

Internally, this uses the [`/execute`](https://minecraft.gamepedia.com/Commands/execute), either `execute at` or `execute positioned`.

### IR Statement

Grammar:
```
"ir" "(" [expression ("," expression)*] ")" IR_BLOCK
```

Example:
```cpp
ir(foo, bar) {
    insn $arg0, $arg1
}
```

Embeds the [[Command IR]] instructions directly into the output. Expressions passed in through parameters are converted to variables `$arg0`..`$argN`. Only types that can be converted to IR types can be passed in.

### Block statement

Grammar:
```
"{" statement* "}"
```

Example:
```cpp
{
    int x = 10;
    foo();
}
```

A block statement is a list of zero or more statements. The statements are evaluated in sequence. Within a
block statement a new scope is created: Variables defined inside the block are inaccessible from outside the statement.
Accessible definitions before the block statement remain accessible inside the block.

### Continue and Break statements

Grammar:
```
"continue" ";" -> continue_statement
"break" ";" -> break_statement
```

These statements are only valid within a surrounding loop.

`continue` will cause a jump in execution to the end of the loop body.

`break` will exit the loop entirely.

### Return statement

Grammar:
```
"return" expression? ";"
```

Exits the current function. If the function's return type is `void` then the expression must be omitted. Otherwise the result of the expression must have the same type as the function's return type.

### Expression statement

Grammar:
```
expression? ";"
```

Evaluates the expression.

## Expressions

CBL expressions are very similar (if not identical) to many C-like languages. Refer to the [C++ expression](https://en.cppreference.com/w/cpp/language/expressions) reference for operators and precedence.

Listed below are expressions specific to CBL.

### Filter expression

Grammar:
```
"filter" "(" IDENT "in" expression ")" "{" (expression ";")* "}"
```

Example:

```cpp
filter (e in Game.entities) {
    e.type == Entities.armor_stand;
    e.has_tag("MyTag");
};
```

`filter` will apply a list of conditions that must be true to each item in the input expression. Currently it only handles the `EntityCollection` type.

Each entity in the collection is tested to match all of the filter conditions (conditions are ANDed together), the filter expression returns another `EntityCollection` object with the filters applied.

Important note: Filter expressions are only evaluated when something requests an item from the result, (e.g. with the `for .. in` statement).

Filter expressions can be combined to create a compound filter:
```cpp
EntityCollection filter1 = filter(e in Game.entities) {
    e.type == Entities.armor_stand;
}
EntityCollection filter2 = filter(e in filter1) {
    e.has_tag("MyTag");
}
```
`filter2` is an equivalent filter to the example above.

Filters are designed to compile into a [selector](https://minecraft.gamepedia.com/Commands#Target_selectors),
the above example compiles into the command: `execute as @e[type=minecraft:armor_stand,tag=MyTag] run`

### Await expression

Grammar:

```
"await" unary_expression
```

Example:
```cpp
async void my_async() {
    await another_async();
}
```

Part of the async/await pattern. To call an `async` function, await must be prefixed before a function call expression.
Await is only allowed if the current function is `async`.

Await will cause the current execution to pause until the function being awaited triggers a resume. It may seem as though a "pause" would inhibit the execution of the function being awaited, but it works with the means of a synchronization primitive: the game tick (`Game.tick()`). Although not literally, imagine the code is executed in a virtual machine driven by the game tick: each tick an arbitrary amount of code is executed. If the code triggers the synchronization primitive then the virtual machine pauses. The rest of Minecraft's engine continues until the next tick, once the next tick occurs the VM is woken up to resume where it left off.

### Vector expression

Grammar:
```
"(" expression ("," expression)+ ")"
```

Example:
```cpp
(10.5, 20.0, -3.5)
```

A convenience expression to construct a vector with a fixed length with each component holding the given values.

Currently only `vec3d` is supported, i.e a 3-dimension vector of `decimal`s.

## Declarations

### Variable declaration

Grammar:
```
(1) type_name IDENT
(2) type_name IDENT "[" INT_CONSTANT "]"
```

Example:
```cpp
int x;
```

Declares a variable of the given type with the given name. (1) declares a single variable, (2) creates an array
of the variable with a fixed length.

Currently the only array type supported is `int`.

Global and local variable declarations can have an optional initializer:

```cpp
int globalVal = 1;

void main() {
    int x = 10; // Assignment initializer
    mytype t(1, 2, 3); // Constructor initializer
}
```

### Function declaration

Grammar:
```
func_declaration: async_func_decl
async_func_decl: ASYNC? inline_func_decl
inline_func_decl: INLINE? func_declaration_
func_declaration_: type_name (type_name "::")? (IDENT | "operator" OPERATORS) "(" param_list ")"

function_definition: event_handler? func_declaration block_statement
```

Example:

```cpp
inline void my_type::foo(int param) {
}
```

A function declaration states that a function with the given signature exists but does not define (give the implementation of) it.

A function definition declares the function and also provides the implementation.

Function declarations can also be an operator overload, the same as in C++.

### Constructor declaration

Grammar:
```
ctor_declaration: "constructor" "(" param_list ")"

ctor_definition: ctor_declaration block_statement
```

Example:
```cpp
constructor(int param) {
    this.foo = param;
}
```

Semantically the same as a function definition but with a return type of `void`.

### Event handlers

Grammar:
```
event_handler: "[" "Event" conditional_expression [":" "{" (event_condition ("," event_condition)*)? "}"] "]"
event_condition: IDENT ("." IDENT)* ":" conditional_expression
```

Example:
```cpp
[Event Events.placed_block : {event.item.item: "minecraft:stone"} ]
void on_placed_stone() {
}
```

This example adds an event handler onto the `on_placed_stone` function. The function will be executed whenever
a player places a stone block.

See [Event Handlers](https://github.com/simon816/Command-Block-Assembly/wiki/Command-IR#event-handlers) in the
Command IR documentation for how it's implemented.

### Type declaration

Example:
```cpp
type MyType {
    int prop1;
    decimal prop2;
    constructor(int p1, decimal p2) {
        this.prop1 = p1;
        this.prop2 = p2;
    }
    int operator +(int i) {
        return i + this.prop1;
    }
}
```

Custom types can be defined using the `type` declaration.

Variable declarations must appear before any function declarations, and cannot appear after the first function is declared. (This is because the exact structure in memory must be known for the `this` parameter).

Every function attached to a custom type has an implicit `this` parameter. The `this` parameter is automatically inserted into the definition and into any invocations of the function.

The `this` parameter is an instance of the type, all variable members have their current values.

Operator overloading enables type instances to be used in expressions involving operators, as long as an overload exists.

### Singleton declaration

```cpp
singleton SI {
    int foo;
    void bar() {
    }
}
```

A singleton is similar to a `type` except only one instance exists.
