
### [Iterating Over Slices In Go](https://www.ardanlabs.com/blog/2013/09/iterating-over-slices-in-go.html)

- Difference between functional programming language and imperative programming language
> A functional programming language does not allow you to change the state of a variable or a value once it has been created and initialized. This means variables and values are immutable, they can’t be changed.A functional programming language wants you to think in terms of mathematical functions that take input and produce a result.

> In an imperative programming language we can create variables and values that are mutable, or can be changed.

- In Go everything is pass by value
> In Go everything is pass by value and it is really important to remember that. We can pass by value the address of an object or pass by value a copy of an object.

> I can’t tell you when you should use a pointer or when you should use a copy. Just remember that Go is going to pass everything by value. That includes function parameters, return values and when iterating over a slice, map or channel.

- Iterate over a channel
> The key to making this program work is the fact that a closed channel is always in the signaled state. That means any read on the channel will return immediately. If the channel is empty a default value is returned. 

But in my opinion, it does not make much sense to use a *buffered channel* to just hold some value for other party to retrieve like this.

### [Iterators in Go](https://ewencp.org/blog/golang-iterators/)

- > When writing Go code, it often feels like a (slightly verbose) scripting language, but has nice type-safety and good performance.
- Although the author likes *channel* pattern even when the test result shows that it has bad performance, personally, I like *Stateful Iterator* pattern more:

```go
type intStatefulIterator struct {
    current int
    data    []int
}

func (it *intStatefulIterator) Value() int {
    return it.data[it.current]
}
func (it *intStatefulIterator) Next() bool {
    it.current++
    if it.current >= len(it.data) {
        return false
    }
    return true
}
func NewIntStatefulIterator(data []int) *intStatefulIterator {
    return &intStatefulIterator{data: data, current: -1}
}

// use it
var sum int = 0
it := NewIntStatefulIterator(int_data)
for it.Next() {
    sum += it.Value()
}

// define interface for "generic"
type StatefulIterator interface {
    Value() int
    Next() bool
}
```

- A nice example to show how to [benchmark test in golang](https://github.com/ewencp/golang-iterators-benchmark/blob/master/iterator_test.go)