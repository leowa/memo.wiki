
### [Iterating Over Slices In Go](https://www.ardanlabs.com/blog/2013/09/iterating-over-slices-in-go.html)
- Difference between functional programming language and imperative programming language
> A functional programming language does not allow you to change the state of a variable or a value once it has been created and initialized. This means variables and values are immutable, they can’t be changed.A functional programming language wants you to think in terms of mathematical functions that take input and produce a result.

> In an imperative programming language we can create variables and values that are mutable, or can be changed.

- In Go everything is pass by value
> In Go everything is pass by value and it is really important to remember that. We can pass by value the address of an object or pass by value a copy of an object.

> I can’t tell you when you should use a pointer or when you should use a copy. Just remember that Go is going to pass everything by value. That includes function parameters, return values and when iterating over a slice, map or channel.

- Iterate over a channel

```
```