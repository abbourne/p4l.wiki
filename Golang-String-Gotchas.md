# Golang String Gotchas

In Phillip Compeau's [Finding Replication Origins in Bacterial Genomes](https://www.youtube.com/watch?v=XWy7_bZ1apw) lecture, we needed a function to find the reverse complement of a string of characters representing a nucleotide (ATGC).
Its pretty simple:
```go
  func reverseComplement(dna string) string {
      return reverse(complement(dna))
  }
```
Let's start with reversing a string. Phillip's string reverse function looks like this The "P" the name indicates Phillip's version:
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
Let's try this with an ASCII string:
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

- I can only see 9 characters in the string. Why does len(s2) return a length of 13??
- Why do the Unicode characters "世界" get all messed up when we reverse the string?
- Why do `reverseP` and `reverseB` give such different results? `reverseP` seems to have skipped over some characters 

The answer is that Go strings are represented using the UTF8 format. UTF8 is a very compact, efficient string format that is used by over 95% of the world's web pages, and has become the defacto standard for representing strings of text. One of its many great features is that it's backwards compatible with ASCII - all 7-bit ASCII values are represented as they always were, in a single byte.

But Unicode characters are represented in UTF8 as multibyte characters of either 2 or 3 bytes. So UTF8 actually has a variable-sized character length!

The "世界" characters are each 3 bytes long. This means the UTF8 string "Hello, 世界" is actually 13 bytes long!

When we work with Go strings as slices, we are treating the string as a read-only slice of bytes, not as a slice of Unicode characters. The string reverse function simply reverses all the bytes in the slice, so it messes up the UTF8 multibyte characters.

As long as your strings only contain ASCII, you can treat Go strings as a read-only slice of bytes and everything will be fine. But if they have Unicode characters, you need to be a little more careful. Go has the data type "rune" to represent a Unicode character, and functions for working between runes and UTF8 strings.

The simplest way to reverse a string is to use [stringutils.Reverse()](https://godoc.org/github.com/golang/example/stringutil) in the Go standard library!

Since strings are really just an immutable array of bytes, it's pretty trivial to convert between strings and a byte slice: 

    // See https://yourbasic.org/golang/convert-string-to-byte-slice/
    // Convert a string to a slice of bytes (byte is a type alias for int8)
    b := []byte("ABC€")
    fmt.Println(b) // [65 66 67 226 130 172]
    
    // Convert a slice of bytes to a string
    s := string([]byte{65, 66, 67, 226, 130, 172})
    fmt.Println(s) // ABC€
    
    // See: https://yourbasic.org/golang/convert-string-to-rune-slice/
    // Convert a string to a slice of runes (rune is a type alias for int32)
    r := []rune("ABC€")
    fmt.Println(r)        // [65 66 67 8364]
    fmt.Printf("%U\n", r) // [U+0041 U+0042 U+0043 U+20AC]
    
    // Convert a slice of runes to a string
    s := string([]rune{'\u0041', '\u0042', '\u0043', '\u20AC', -1})
    fmt.Println(s) // ABC€�
    
    // Note that these conversions create a new slice, or string, amd so copy the whole underlying data

For more details on how Go implements strings read [The Go Blog - Strings, bytes, runes and characters in Go](https://blog.golang.org/strings) by Rob Pike, one of the Go creators. 

Go by Example has a great summary of "verbs" used in string formatting. %T will print the type of a value!

Finally an interesting bit of trivia: The inventors of UTF8 are Ken Thompson and Rob Pike, who are also two of the inventors of Go (The other father of Go is Robert Griesemer).
