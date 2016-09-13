# Languages

In order to solve problems, genetic programming techniques need a language to describe programs in some problem's domain to be able to solve them. This page will guide you through the process of defining a language in _insert-library-name_.

## A language for symbolic regression

Imagine we had to predict some outcome based on data we've collected. We want to find a function that, given our problem's inputs, predicts the value of the outcome.
If our problem had 3 input variables, one of the solutions could look like this:

```clojure
(defn f
  [x1 x2 x3]
  (+ x2 (- (* x3 1.2) (* x1 0.3))))
```

So, in this example, we are allowing the following symbols to be used in our programs

```
+, -, *, x, const
```

where `x` are program inputs and `const` is some range of real constants.

In _insert-library-name_ this could be coded as

```clojure
(deflang our-lang
  ; Terminal program nodes generators
  [(const (constant (rand 5)))
   (var   (input (rand-int 3)))]
  ; Function program nodes
  [(plus  [e1 e2] (funcall + e1 e2))
   (minus [e1 e2] (funcall - e1 e2))
   (times [e1 e2] (funcall * e1 e2))]
  ; Mutation operator
  (mutation [t]
    [t1 (rand-program our-lang 2 false)
     t2 (rand-program our-lang 2 false)
     s  0.0001]
    (plus t (times (constant s) (minus t1 t2))))
  ; Crossover operator
  (crossover [t1 t2]
    [a (rand)
     b (- 1 a)]
    (plus (times (constant a) t1) (times (constant b) t2))))
```

We defined our language's primitives (terminal and function program nodes) and genetic operators (mutation and crossover).
