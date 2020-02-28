[Knowledge Cores in Large Formal Contexts](https://arxiv.org/abs/2002.11776) provided a wide range of functionalities to analyze core structures in Formal Contexts. These methods are implemented in conexp-clj.

# Definition
Let $$\mathbb{K}=(G,M,I),\mathbb{S}=(H,N,J)$$ be formal contexts with $\mathbb{S}\leq\mathbb{K}$. We call $\mathbb{S}$ a $pq$-\emph{core} of $\context$ for $p,q\in \mathbb{N}$, iff
  + $\mathbb{S}$ is $pq$-\emph{dense}, i.e.,\\ \phantom{a} \hfill $\forall g
    \in H, \forall m \in N: \abs{\{g\}^J} \geq p\wedge\abs{\{m\}^J} \geq q$
  + $\mathbb{S}$ is \emph{maximal}, i.e., \\ \phantom{a} \hfill
    $\nexists O\leq\context: \mathbb{O}\ pq\text{-dense}\wedge \Scon\neq \mathbb{O}\wedge \Scon\leq \mathbb{O}$

# Computing Cores
To compute pq-cores of a context `ctx` we use the `compute-core` function

```clj
(def ctx (make-context [1 2 3 4] [1 2 3 4] <=))
;; => #'user/ctx-1
;;   |1 2 3 4 
;; --+--------
;; 1 |x x x x 
;; 2 |. x x x 
;; 3 |. . x x 
;; 4 |. . . x

(compute-core ctx 2 2)
;;   |2 3 4 
;; --+------
;; 1 |x x x 
;; 2 |x x x 
;; 3 |. x x
```

# Discover interesting pq-cores

To discover particular interesting cores we can investigate the sizes of all pq-cores or the concept lattice size of all pq-cores. One approach for this was discussed in [Knowledge Cores in Large Formal Contexts](https://arxiv.org/abs/2002.11776). We use the `ctx-core-sizes` and `core-lattice-sizes` functions to efficiently compute these sizes.

```clj
(ctx-core-sizes ctx)      ;; [p q size]
;; => [[1 1 16.0] [1 2 12.0] [1 3 8.0] [1 4 4.0] [2 1 12.0] [2 2 9.0] [2 3 6.0] [2 4 0.0]
       [3 1 8.0] [3 2 6.0] [3 3 0.0] [3 4 0.0] [4 1 4.0] [4 2 0.0] [4 3 0.0] [4 4 0.0]]

(core-lattice-sizes ctx)  ;; [p q sizes]
;; => [[1 1 4] [1 2 3] [1 3 2] [1 4 1] [2 1 3] [2 2 2] [2 3 1] [2 4 0] 
       [3 1 2] [3 2 1] [3 3 0] [3 4 0] [4 1 1] [4 2 0] [4 3 0] [4 4 0]]
```
