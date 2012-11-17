As conexp-clj is a general purpose tool for Formal Concept Analysis, it lets you easily work with the basic structure of FCA, namely formal contexts.  This page discusses in which ways conexp-clj can work with and on formal contexts.

## Creating Formal Contexts

conexp-clj lets you easily create formal contexts in a number of ways.  We shall describe some of them in the following.

A context (G,M,I) consists of two sets G and M and an incidence
realtion I between G and M. G is a set of objects, M is a set of
attributes and gIm can be read as g has the attribute m. To create
a context you only have to define these sets. There a (at least)
three options:

### Using a defined relation

The fasted way to construct a formal context is just by writing it down, as in the following example.

    user=> (def ctx-1 (make-context [1 2 3] [1 2 3] <=))
    #'user/ctx-1

To see the formal context, just evaluate its variable explicitly

    user=> ctx-1
      |1 2 3 
    --+------
    1 |x x x 
    2 |. x x 
    3 |. . x 

### Defining all sets explicitly

This is the ordered set called *Chevron* (in ASCII Art, don't type this into the prompt)

     5   6
    | \ / |
    |  4  |
    2     3
     \   /
       1

To obtain a formal context for this, we can use the following command

    user=> (def ctx-2 (make-context #{1 2 3 4 5 6}
                                    #{1 2 3 4 5 6}
                                    #{[1 1] [1 2] [1 3] [1 5]
                                      [1 6] [2 2] [2 5] [3 3]
                                      [3 6] [4 4] [4 5] [4 6]
                                      [5 5] [6 6]}))
    #'user/ctx-2
    user=> ctx-2
      |1 2 3 4 5 6 
    --+------------
    1 |x x x . x x 
    2 |. x . . x . 
    3 |. . x . . x 
    4 |. . . x x x 
    5 |. . . . x . 
    6 |. . . . . x 
  
One can enter the cross-table explicitly, using the function `make-context-from-matrix`, like this

    user=> (def ctx-3 (make-context-from-matrix 6 6
                                                [1 1 1 0 1 1
                                                 0 1 0 0 1 0
                                                 0 0 1 0 0 1
                                                 0 0 0 1 1 1
                                                 0 0 0 0 1 0
                                                 0 0 0 0 0 1]))
    #'user/ctx-3

Here, instead of writing out the sets of objects and attributes explicitly, we have just entered their cardinality `6`.  With this, the set of objects and attributes automatically gets set to `#{1 2 3 4 5 6}`.  From time to time, this make safe some typing time.

### Using a custom function

This will create a formal context with G = M = {1,2,3,4,5,6} and (n,m) in I if and only if gcd(n,m) = 1:

    user=> (def ctx-4 (make-context [1 2 3 4 5 6]
                                    [1 2 3 4 5 6]
                                    (fn [x y]
                                      (= 1 (gcd x y)))))
    #'user/ctx-4
    user=> ctx-4
      |1 2 3 4 5 6 
    --+------------
    1 |x x x x x x 
    2 |x . x . x . 
    3 |x x . x x . 
    4 |x . x . x . 
    5 |x x x x . x 
    6 |x . . . x .                  

### Creating Random Contexts

For some experiments it is often helpful to randomly create contexts.  Here is how this can be done in conexp-clj.  Of course, the exact result is probably not the one you see here

    user=> (rand-context #{1 2 3} 0.5)
      |1 2 3 
    --+------
    1 |. . x 
    2 |x x x 
    3 |x x . 

Here, the first parameter is the set of objects and attributes and the second parameter is the probality for the incidence.

## Working with Formal Contexts

Having created a formal context, there a plenty of possibilities to work with it.  To illustrate this, let us define the Chevron again

    user=> (def ctx-1 (make-context-from-matrix ['a 'b 'c 'd 'e 'f]
                                                ['a 'b 'c 'd 'e 'f]
                                                [1 1 1 0 1 1
                                                 0 1 0 0 1 0 
                                                 0 0 1 0 0 1
                                                 0 0 0 1 1 1
                                                 0 0 0 0 1 0
                                                 0 0 0 0 0 1]))
    #'user/ctx-1

Note that `'a` denotes the symbol named a.

### Basic Accessors

The most basic operation on formal contexts is to retrieve its components.  This can be done as follows

    user=> (objects ctx-1)
    #{a c b f d e}
    user=> (attributes ctx-1)
    #{a c b f d e}
    user=> (incidence ctx-1)
    #{[a a] [c c] [b b] [f f] [d d] [e e] [d e] [a c] [c f] [a b] [a f] [b e] [a e] [d f]}

### Clarifying and Reducing Contexts

To see if `ctx-1` is clarified, you can also use

    user=> (object-clarified? ctx-1)
    true
    user=> (attribute-clarified? ctx-1)
    true

or both steps at once using

    user=> (clarified? ctx-1)
    true

If `ctx-1` would not be clarified, one could obtain a clarified version of `ctx-1` by using

    (clarify-attributes ctx-1)
    (clarify-objects ctx-1)
    (clarify-context ctx-1)

As another example, for `ctx-1`, we could for instance compute the arrow relations (e.g. to see which objects or attributes are irreducible)

    user=> (up-arrows ctx-1)
    #{[b f] [f e] [c e] [a d] [e b] [d c] [d b] [e f] [f c]}
    user=> (down-arrows ctx-1)
    #{[b c] [c b] [b f] [c e] [a d] [d a] [d c] [d b] [b a] [c a]}

To directly see whether `ctx-1` is reduced, one could also use

    user=> (reduced? ctx-1)
    false

and to obtain a reduced version of `ctx-1`

    user=> (reduce-context ctx-1)
      |b c d e f 
    --+----------
    a |x x . x x 
    b |x . . x . 
    c |. x . . x 
    d |. . x x x 

### Derivation Operations

Now I want to get all objects, which attribute a and b have in common

    (attribute-derivation ctx-1 #{'a 'b})

If you want to compute the closure of a given set of objects or attributes in our context use

    (context-attribute-closure ctx-1 #{'a 'b})
    (context-object-closure ctx-1 #{'a 'b})

We can compute all intents and extents via

    (extents ctx-1)
    (intents ctx-1)
  
To get all formal concepts use

    (concepts ctx-1)

If you are only interested in the number of formal concepts, you can instead write

    (count (concepts ctx-1))

You can compute the concept lattice via

    (concept-lattice ctx-1)

Note that this will not give you a picture of the lattice, but a representation of the algebraic structure.  To get an picture of the lattice, do the following

    (use 'conexp.contrib.draw)
    (draw-lattice (concept-lattice ctx-1))

### Canonical Base

You get the canonical base with (who would have guessed that!)

    (canonical-base ctx-1)

### Further Operations

There a several further operations you can do with contexts, e.g. the
apposition. We define two contexts:

    (def ctx-1 (make-context #{1 2 3} #{1 2 3} < ))
    (def ctx-2 (make-context-from-matrix [1 2 3]
                                         ['a 'b 'c 'd]
                                         [1 1 0 1
                                          1 0 1 0
                                          0 0 1 1]))

The apposition of these two contexts is

    (context-apposition ctx-1 ctx-2)

To compute the dual context (and save it as ctx-3) we use

    (def ctx-3 (dual-context ctx-2))

Now we can build the subposition of context 1 and context 3:

    (context-subposition ctx-1 ctx-3)
 
If you want to invert a given context use

    (invert-context ctx-1)

You can create a composition of two contexts with

    (context-composition ctx-1 ctx-2)

The union of two contexts is created by

    (context-union ctx-1 ctx-2)

Sum to contexts with

    (context-sum ctx-1 ctx-2)

To compute the intersection of two contexts use

    (context-intersection ctx-1 ctx-2)

The context product goes like this

    (context-product ctx-1 ctx-2)

If you want to do a context semiproduct

    (context-semiprodukt ctx-1 ctx-2)

Compute Xia's product

    (context-xia-product ctx-1 ctx-2)
