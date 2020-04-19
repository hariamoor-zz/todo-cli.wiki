# More General CS Asides

These are points about broader concepts in programming that come up in the tutorial but aren't quite isolated to Rust.

## Aside: Sum Types

This, to the uninitiated, must be strange: the enum seems to be able to reference other fields, like the index or the description. This is not a struct. In type theory, this is a sum type.

Sum types are "labelled choices." The choices may be different per label too, and different labels can have the same "choices." In particular: for our `Instruction`, there are 4 labels: `Add`, `Remove`, `Modify`, and `Print`. Each label has different choices: such as the `usize` index in `Remove`.

These are called `enum`s since Java, C, and C++ enumerations are the labels without the choices necessarily enforced. Another similar construct is a `union` from C and C++, but those are the choices without the labels enforced. Rust `enum`s are both. Have your labels and choices too!

If you'd like to read more about sum types, know that there is not much of an end to what you'd be reading. As a teaser, here's some magic:

```rust
pub enum BinaryTree<T> {
    Node(Box<BinaryTree<T>>, T, Box<BinaryTree<T>>),
    Empty
}
```

If you read `Box` as "pointer to", you may recognise a binary tree structure. Such recursive trees are broadly applicable as parts of finite state machines or programming language parse trees. But there's more! These structures arise in a confluence of catagory theory and type theory while appearing in useful code.

This appears under various names in various languages. In particular:

| Alias | Where it Appears | Link |
|---|---|---|
| Disjoint Union | Set theory | [Wikipedia](https://en.wikipedia.org/wiki/Disjoint_union) |
| Tagged Union | It's a synonym for sum type | [Wikipedia](https://en.wikipedia.org/wiki/Tagged_union) which includes various implementations of it too |
| Coproduct | Category theory | [Wikipedia](https://en.wikipedia.org/wiki/Coproduct) |

## Aside: The Builder Pattern

The above structure where `.` are chained to form a representation of some data and then a final `.get` function converts or uses the representation, providing a more useful form to the user of the library. This is a useful pattern for libraries to expose complicated and flexible functions while staying legible its to users.

Here is a [Java-based tutorial](https://www.geeksforgeeks.org/builder-design-pattern/) and here is [a boarder tutorial](https://refactoring.guru/design-patterns/builder).

## Aside: 3 Tier Architecture

This may seem like a strange aside for a CLI tool, but scrolling around might reveal that we link being generalists and have a boarder view on even seemingly simple things.

The week 2 tutorial discusses the use of RAM vs. disk for persisting storage, but this distinction does not just apply to our CLI app, or even CLI apps in general.

The broader view, particularly used in web apps, is called a 3-tier architecture. This abstracts over user interactions with apps on any scale, from giants like Google and Facebook, to even our microscopic tutorial. The tiers used are:

| Tier | Definition | Where in our tutorial? | Other examples |
|---|---|---|---|
| The frontend | The skin of the application that the user sees | cli.rs | React, Vue, Angular,...|
| The backend | The nervous system that controls what the application does | api.rs | Flask, Django, Node (Express), Rocket |
| The data store | The memory of the application. | Our use of serde | Mongo, MySQL, Firebase,... |

(The vulgar may even think of clap as our component-driven frontend framework.) There are a lot of people dying to evangelize this way of thinking -- [find them here](https://lmgtfy.com/?q=3-tier+architecture).

## Aside: Dynamic Dispatch

In particular: this talks about polymorphism. In Rust, polymorphism is handled through `trait`s. [The Rust book](https://doc.rust-lang.org/1.8.0/book/traits.html) explains this well, but here we'll focus on to implement them.

Rigoursly, let's consider the serialization trait serde uses. This trait effectively assures us that any serializable type has a function as described [here](https://docs.serde.rs/serde/ser/trait.Serialize.html#tymethod.serialize). The type signature basically says that a serializable type has a function `serialize` that takes in a reference of the type and a serializer and outputs a result (based on the serializer). We can suppose that the serializer is "a thing that writes things in a format" for the time being -- if you're interested in the details, the link above can lead you down the appropriate rabbit holes.

However, if you want to, say, write to a serializer you wrote (don't write a serializer, import it, but this is an example), you'd start out with:

```rust
fn write_to_a_given_serializer<T, S>(writee: &T, writer: YourMagicSerializer)
where T: Serializable,
{
    // TODO: this would need error handling to compile, but this much suffices for our example
    writee.serialize(writer);
}
```

But now, what is `T`? And how does the compiler know which function to actually call when it gets there? Those familliar with assembly know that the `call` instruction inevitably needed needs an address, but how does Rust find it?

If you've suffered under `virtual` functions in C++ or any polymorphism in Java, you may say "vtable lookup." This is a solution that can be costly. It entails looking for the right function from a table of functions per type. In particular, the `where T: Serializable` becomes an array of functions and `serialize` becomes, for example, index 0. It was not favored until faster branch prediction made the lookup even somewhat feasible.

Another trick, is to make many copies of the function -- one per `T`. This has benefits too -- the lookup doesn't have to happen. But this might blow the instruction cache. This is called monomorphization.

Rust chooses which approach to take based on the number of generic parameters (a heuristic for how many copies of the function monomorphization would create).
