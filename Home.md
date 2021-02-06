# Monocly 
Welcome to Monocly, the R&D lab for Monocle 3. We grow experiments here, adding them back into the Monocle `3.x` branch as they mature, or deleting them and replacing them with confirmed `3.x` code as we go. This codebase will not "become" Monocle 3; it is a source of ideas & code to be copied back into the main repo.

# Focus
Focus is the flagship feature of Monocle 3, currently being developed here in Monocly. It is a new macro that handles 80% of the common macro use cases requiring no particular knowledge of optics, using a conventional approach that would be familiar to users of XPath or jq. 

### Example:

`Focus[Company](_.employees.each.role.bonus.some)`  // Generates a `Traversal[Company, Money]`

`bobsBurgers.focus(_.employees.each.role.bonus.some).getAll()` // Applies the generated traversal to `bobsBurgers`, returning a `List[Money]`

## Contributing to Focus
The front door to the Focus macro lives at [optics.poly.Focus](https://github.com/optics-dev/Monocly/blob/master/src/main/scala/optics/poly/Focus.scala). The implementation is all marked package-private, and stashed away in [optics.internal.focus](https://github.com/optics-dev/Monocly/tree/master/src/main/scala/optics/internal/focus). We welcome contributors, it's a great way to cut your teeth on Scala 3 metaprogramming. Look out for the issues marked as "Good first issue"!

### Scala 3 macros
Scala 3 macros, for most writers, consist of nested quotes (`'{...}` for terms, `'[...]` for types) and splices `${...}` which dynamically assemble code inside the compiler, in a way that would be fairly familiar to macro users in other languages like Lisp. You can learn more about them [here](http://dotty.epfl.ch/docs/reference/metaprogramming/toc.html).

### Cake pattern
The Focus codebase uses the so-called "cake pattern", meaning that functions live in traits, and dependencies between the traits are expressed as self-types, that is `class MyModule {this: SomeOtherModule => ...}`. This is because we need to access the internals of TASTy (Typed Abstract Syntax Trees, Scala's pre-bytecode intermediate language that allows for compatibility and translation between Scala versions), which are accessible inside the `.reflect` property of `scala.quoted.Quotes`. 

