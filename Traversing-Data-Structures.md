**UNDER_CONSTRUCTION!**

I've been using a functional approach to traverse data structures, especially collections like arrays, lists, maps/dictionaries, and strings since I cut my teeth on Lisp-like languages and SmallTalk in the 1980s. I invariably get burnt with "fencepost problem" bugs when trying to iterate or structures with for or while loops. Start with 0 or 1? end at n, or n-1, or n-j-1 is the size start-end or start-end-1 or...???

For idiomatic go, all we have is the `for ... range` loop. Better than nothing, but not great. 

The code associated with this wiki page is found at [billsutil](https://github.com/abbourne/p4l/tree/master/billsutil)

## Yes I Know I Shouldn't Do This!

Creating higher-order functions to abstract procedures that require traversing data structures is currently considered to be a questionable practice in Go. The fundamental issue is as follows:

* Higher-order functions traverse data structures must take some function to operate on elements of the data structure.
* The function passed in, as well as the higher-order function itself must _both_ be typed.
* Go does not yet support generics, so higher-order traversal functions must be tied to a particular type, which is extremely restrictive.
* One could use reflection to get around the typing issue, but the compiler will generate inefficient code, and you risk run-time typing errors. 

See:

* [Summary of Go Generics Discussions](https://docs.google.com/document/d/1vrAy9gMpMoS3uaVphB32uVXX4pi-HnNjkMEgyAHX4N4/preview)
* [proposal: Go 2: Higher Order Collection Functions #31513](https://github.com/golang/go/issues/31513)

## Introducing Higher-Order Functions for Traversal

See [Go by Example: Collection Functions](https://gobyexample.com/collection-functions)
