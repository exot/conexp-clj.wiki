conexp-clj is written in [Clojure](http://www.clojure.org), a modern dialect of Lisp.  It is the purpose of this page to introduce some of the basic concepts of Clojure which are important to know when working with conexp-clj.  Also, conexp-clj inherits some of Clojure notational idiosyncracies, which we also want to discuss here.

Of course, this is not a tutorial on programming in Clojure.  For this, consult the documatation on http://www.clojure.org.

## Notational Idiosyncracies

The most obvious difference between Clojure and standard math notation are

1. Infix notiation
2. Special syntax for tuples and sets

We shall explore infix notation (by means of examples) in the following section.

The special syntax Clojure brings with it for tuples and sets are as follows: the tuple (1,2,3) is written in Clojure as
    
    [1 2]
    [1, 2]

(the comma is obtional and has the same semantics as a whitespace character)

The reason you cannot use parenthese for tuples is that, as a Lisp, Clojure uses these to represent function calls (in particular) or just lists (in general).  We shall revisit this in the third section.

Sets have their own syntax in Clojure, as {1,2,3} is written as

    #{1 2 3}

This is because the syntax `{1 2 3 4}` is reserved for hash-maps, i.e. functions that map keys to values.

## Expressions

tbd

## Functions

tdb