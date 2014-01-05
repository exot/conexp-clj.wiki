Implications are a fundamental means to express dependencies between attributes within
formal contexts.  Because of this importance, `conexp-clj` provides a wide range of
functionality for implications.

## Basic Operations on Implications

Implications are defined by means of the function `make-implication`, which gets two sets
as arguments (the *premise* and the *conclusion* of the implication).

```clj
(make-implication #{1} #{2})
;; (#{1} ⟶ #{2})
```

The arguments can be anything `seqable`, for example vectors or lists; the arguments will
be converted to sets automatically.

```clj
(make-implication [1] '(2))
;; (#{1} ⟶ #{2})
```

There is also a macro `impl`, which provides some kind of easier generation of
implications.

```clj
(impl 1 2 3 ==> 4 5 6)
;; (#{1 2 3} ⟶ #{4 5 6})
```

Everything before the token `==>` will be an element of the premise, and everything after
it will be in the conclusion.  Note that both can be empty.

```clj
(impl ==> 4 5 6)
;; (#{} ⟶ #{4 5 6})
(impl 1 2 3 ==> )
;; (#{1 2 3} ⟶ #{})
(impl 1 2 3) ; will produce a warning
;; (#{1 2 3} ⟶ #{})
```

Having an implication, its premise and conclusion can be accessed by the same-named
functions, `premise` and `conclusion`.

```clj
(premise (make-implication #{1} #{2}))
;; #{1}
(conclusion (make-implication #{1} #{2}))
;; #{2}
```

To test something for being an implication or not, one can make use of `implication?`

```clj
(implication? (impl ==>))
;; true
(implication? 1)
;; false
```

Having an implication, one can test whether a set respects this implication, and whether
this implication holds withing a formal context.

```clj
(def implication (impl 1 ==> 2))
;; #'user/implication
(respects? #{1 2} implication)
;; true
(holds? implication (diag-context 5))
;; false
```

Implications are closely related to closure operators, and indeed every set of
implications induces one (and every closure operator on sets can be described in this
way).  `conexp-clj` provides the function `clop-by-implications` to obtain this closure
operator.  Underlying this function is `close-under-implications`, which computes the
inclusion-minimal set of a given set which respects all given implications.

```clj
(close-under-implications [(impl 1 ==> 2) (impl 2 ==> 3)] #{1})
;; #{1 2 3}
```

Based upon such closure operators, basic logical notions such as *entailment* for
implications can be decided.  The function `follows?` (or `follows-semantically?`, for
historical reasons) provides this functionality.

```clj
(follows? (impl 1 ==> 3) [(impl 1 ==> 2) (impl 2 ==> 3)])
;; true
```

Moreover, one can decide whether sets of implications are *equivalent*
(`equivalent-implications?`), i.e. have the same induced closure operator and whether a
set of implications is *minimal* (`minimal-implication-set?`), i.e. whether no
implications can be removed from the set without changing the induced closure operator.
If a set is not minimal, a minimal subset can be generated using `irredundant-subset`.

If a formal context is given, one can check whether a set of implications is *sound*
(`sound-implication-set?`), i.e. whether all implications in this set hold in the given
formal context, and whether the set of implications is *complete*
(`complete-implication-set?`), i.e. every implication which holds in the formal context
already follows from the given set of implications.  However, note that checking for
completeness is a rather expensive operation (at least, if the implications are sound).

## Computing Bases

TBD

## Association Rules

TBD
