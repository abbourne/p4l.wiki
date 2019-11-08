# Golang String Gotchas

## How Go's `string` Type Works

In Phillip Compeau's [Finding Replication Origins in Bacterial Genomes](https://www.youtube.com/watch?v=XWy7_bZ1apw) lecture, we needed a function to find the reverse complement of a string of characters representing DNA sequence, which is
a sequence of 4 nucleotides represented by the characters 'A', 'T', 'G', 'C'.
Its pretty simple:
```go
  func reverseComplement(dna string) string {
      return reverse(complement(dna))
  }
```
Let's start with reversing a string. Phillip's string reverse function looks like this. The "P" in the name indicates its Phillip's version:
```go
  func reverseP(s string) string {
	s2 := ""
	n := len(s)
	for i := range s {
		s2 += string(s[n-1-i])
	}
	return s2
  }
```
He was only dealing with ASCII strings, and it's definitely the right approach for the task at hand. But if you use the function on strings that contain Unicode characters, you will see some strange results! It has to do with the way Go implements strings.

Here's another slightly different implementation (B is for Bill)
```go
  func reverseB(s string) string {
      s2 := ""
      for i := len(s) - 1; i >= 0; i-- {
          s2 += string(s[i])
      }
      return s2
  }
```
Let's try these with an ASCII string:
```go
    s1 := "ATGC"
    fmt.Println("Input string:", s1, "is length: ", len(s1))
    fmt.Println("ReversedP:", reverseP(s1))
    fmt.Println("ReversedB:", reverseB(s1))
```

This will output:
```
  Input string: ATGC is length:  4
  ReversedP: CGTA
  ReversedB: CGTA
```
Just as we expect.

On the main Golang page, the Hello World example is written with the string "Hello, 世界". It demonstrates Go's full support for Unicode characters. Let's try reversing this string:
```go
    s2 := "Hello, 世界" //copied from https://golang.org
    fmt.Println("Input string:", s2, "is length:", len(s2))
    fmt.Println("ReversedP:", reverseP(s2))
    fmt.Println("ReversedB:", reverseB(s2))
```
This will output:
```
    Input string: Hello, 世界 is length: 13
    ReversedP: ç¸ä ,l
    ReversedB: ç¸ä ,olleH
```
Yikes! What gives here?

- I can only see 9 characters in the string. Why does `len(s2)` return a length of 13??
- Why do the Unicode characters "世界" get all messed up when we reverse the string?
- Why do `reverseP` and `reverseB` give such different results? `reverseP` seems to have skipped over some characters 

The answer is that Go strings are represented using the UTF8 format. [UTF8](https://en.wikipedia.org/wiki/UTF-8) is a very compact, efficient string format that is used by over 95% of the world's web pages, and has become the defacto standard for representing strings of text. One of its many great features is that it's backwards compatible with ASCII - all 7-bit ASCII values are represented as they always were, in a single byte. Unicode characters are represented in UTF8 as multibyte characters of either 2 or 3 bytes. So UTF8 actually has a variable-sized character length! An interesting bit of trivia: The inventors of UTF8 are Ken Thompson and Rob Pike, who are also two of the inventors of Go (The other father of Go is Robert Griesemer).

The "世界" characters are each 3 bytes long. This means the UTF8 string "Hello, 世界" is actually 13 bytes long, even though it contains 9 characters.

When we work with Go strings as slices, we are treating the string as a read-only slice of bytes (so it gets treated as type `[]byte` under the hood), not as a slice of Unicode characters. 

- The reverseB function simply reverses all the bytes in the slice, so it messes up the UTF8 multibyte characters.
- The failure mode of reverseP is a little more complicated. That's because when `range` is used with a string it ranges over the UTF8 characters, not the bytes. So `range` over "Hello, 世界" will set `i` to 0,1,2,3,4,5,6,7,10 in succession.`i` will never take on the values of 8,9,11,12 even though these are valid indices when extracting bytes fro a string.

As long as your strings only contain ASCII, you can treat Go strings as a read-only slice of bytes and everything will be fine. But if they have Unicode characters, you need to be a little more careful. Go has the data type `rune` to represent a Unicode character, and functions for converting between runes and UTF8 strings. `rune` is just an alias for `int32`, a 4-byte integer. (and `byte` is an alias for `uint8`)

If you really want to know the most efficient, Go idiomatic way to safely reverse a string, look at the implementation of [stringutil.Reverse()](https://godoc.org/github.com/golang/example/stringutil). Here's a version I edited for clarity:
```go
   // This version works for runes and is very efficient.
   // We create an array of runes (which is mutable) and do the reverse in place
   // We index from the front and the back, replace the 2 characters, then move 1 step toward the
   // middle of the array from both ends and repeat.
   // This is the implementation of the stringutil.Reverse example at https://github.com/golang/example
   // Its the Go idiomatic way to reverse a string
   func reverse(s string) string {
       r := []rune(s) //convert from a string to an array of runes. Go will "unpack" the UTF8 into runes 
       for front, back := 0, len(r)-1; front < len(r)/2; front, back = front+1, back-1 {
	    r[front], r[back] = r[back], r[front]
       }
       return string(r) // And convert from a []rune array back to a UTF8 string.
   }
```
Lets try it:
```go
   s2 := "Hello, 世界" //copied from https://golang.org
   fmt.Println("Input string:", s2, "is length:", len(s2))
   fmt.Println("Reversed:", reverse(s2))
   fmt.Println("Reversed stringutil:", stringutil.Reverse(s2))
```
This will output:
```
Input string: Hello, 世界 is length: 13
Reversed: 界世 ,olleH
Reversed stringutil: 界世 ,olleH
```
OK sorted! We can reverse any string! I'd encourage you to take the time to walk through in detail how `reverseP`, `reverseB` and `reverse` work and why they give the results that they do.

## Working with `rune`, UTF8 and ASCII bytes

OK. On to the implementation of the `complement` function. We are going to use this as an excuse to examine runes
in a bit more detail.

To complement a DNA string, we replace each nucleotide with the nucleotide it binds to in the opposite strand of DNA. So
```
   A → T
   G → C
   C → G
   T → A
```



__TO DO__

Go by Example has a great summary of "verbs" used in string formatting. %T will print the type of a value!

## Learning More

For more details on how Go implements strings read [The Go Blog - Strings, bytes, runes and characters in Go](https://blog.golang.org/strings) by Rob Pike, one of the Go creators. 

__JUNK__
Here's a set of examples of converting between `[]byte` to/from `string` and `[]rune` to/from `string`
```go
    // See https://yourbasic.org/golang/convert-string-to-byte-slice/
    // Convert a string to a slice of bytes (byte is a type alias for uint8)
    b := []byte("ABC€")
    fmt.Println(b) // [65 66 67 226 130 172] Note how '€' is a 3 byte sequence 226 130 172
    
    // Convert a slice of bytes to a string
    s := string([]byte{65, 66, 67, 226, 130, 172})
    fmt.Println(s) // ABC€
    
    // See: https://yourbasic.org/golang/convert-string-to-rune-slice/
    // Convert a string to a slice of runes (rune is a type alias for int32)
    r := []rune("ABC€")
    fmt.Println(r)        // [65 66 67 8364] Note how '€' is 8364 as a rune
    fmt.Printf("%U\n", r) // [U+0041 U+0042 U+0043 U+20AC]
    
    // Convert a slice of runes to a string
    s := string([]rune{'\u0041', '\u0042', '\u0043', '\u20AC', -1})
    fmt.Println(s) // ABC€�
    
    // Note that these conversions create a new slice or string, and so copy the whole underlying data
```

