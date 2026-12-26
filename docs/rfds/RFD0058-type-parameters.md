# RFD 0058 · Type parameters

## Decision

A struct or enum can have type parameters. A program describes its own data with them, and the language gets no further built-in container types.

```
struct Pair<A, B> (a:A, b:B)

enum Tree<T>
  Leaf
  Node(Tree<T>, T, Tree<T>)
end

fn sum (t:Tree<i64>) -> i64 effects(read)
  match t
    Leaf => 0
    Node(l, x, r) => sum l + x + sum r
  end

fn main () effects(io)
  p = alloc Pair<i64, str>
  t = Tree.Node(Tree<i64>.Leaf, 5, Tree.Leaf)
  println "{sum t} {size_of Pair<u8, u16>}"   // 5 4
end
```

* A parameter is a name that starts with a capital letter. It stands for any type: numbers of every width, text, structs, enums, collections, other uses of the same type.
* Every use names the types: `Pair<i64, str>`. `Pair` alone is an error that says how many types are missing.
* A case of an enum doesn't have to name them when they are already written down: in the type of the variable, field, parameter or result that the value goes to, or in the values that the case holds. The compiler looks at nothing else, so `t = Tree.Leaf` is an error that asks for `Tree<..>.Leaf`.
* `Pair<i64, str>` and `Pair<i64, i64>` are different types. Passing one for the other is an error, and so is text for an `A` that stands for `i64`.

This is step one of #131. Functions with type parameters are next, then `Option` and `Result` as ordinary enums.

## Why

Of the issues found so far that were language bugs, 22 of 47 were a value of one type read as another. 110 of 164 programs keep something other than numbers in a plain `vec`, which has no element type. Both come from the same gap: data that the built-in types don't cover had to be declared as numbers.

The alternative was one more built-in type for each case, as `Option`, `Result`, `Vec` and `Map` are today. Each has its own code in the compiler, its own error texts and its own section in the manual. A type parameter is one rule for all of them.

## How it works

`struct Pair<A, B>` adds no type to the program, only a description. The first use with new types makes a struct or enum of its own: same fields, with the names standing for the given types while the fields are laid out. From there on it is an ordinary type with its own size, alignment and errors, so the rest of the compiler and every backend stay as they are, and a use costs nothing at run time.

* A field that holds a `Pair<u8, u16>` inside a C struct has the 4 bytes that two such fields need.
* A type that contains itself with ever larger types (`struct Grow<T> (next:Grow<Vec<T>>)`) is an error, found when types nest 16 deep.
* A description is also checked once by itself, so `struct Pair<A, B> (a:A, b:C)` is an error in a program that never uses it.
* `>>` closes two lists of types when a `<` stands right behind a name with a capital letter: `Vec<Pair<i64, Vec<i64>>>`. In `v.len<8>>1` it is still a shift.

## Measurements

Compiling the compiler takes the same time with and without this change: 13.31 to 13.35 billion instructions against 13.32, 569 MB of memory.
