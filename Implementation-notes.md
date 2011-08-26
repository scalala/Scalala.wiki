This page is about the implementation details of scalala. You don't need to know any of this to be able to use scalala. Read on if you are a scalala maintainer, you are extending scalala with your own datatypes, or if you are one of those people who is nosy about code.

# Specialization

For scalala to run with acceptable performance, it must where ever possible avoid boxing and make use of raw arrays for storage. Scala provides the `@specialized` mechanism to help achieve this. However, `@specialized` needs treating with respect and using systematically to make it work well.

## Avoid unqualified `@specialized`

The `@specialized` annotation accepts a list of types for which it will generate specialized code and types. If you leave it out, the compiler will generate an ungodly number of versions of the class or method. The scalala codebase is already big enough without unnecessary bloat. Please follow these simple rules:

* Without special dispensation, never annotate a type with `@specialized` unless you supply the list of types for it to work with.
* For key types, use `@specialized(Int, Long)`
* For value types, use `@specialized(Int, Long, Float, Double`). A small number of lower-level types use `@specialized(Int, Long, Float, Double, Boolean`) for the value type, but this should not be necessary in your code.

## Chain `@specialized`

Ensure all type parameters that end up being used as parameters annotated with `@specialized` are themselves annotated with the same type list. For the compiler to be able to use the specialized operation or constructor, it must:

* Know the concrete type at the call-site, or
* Use a type parameter that is itself `@specialized` to a corresponding type list
* Never specialize on more types than those supported by the type you're chaining to

```scala
// good - returns the DenseMatrix type specialized for Int
def mkIntMatrix() = DenseMatrix(1,2,3,4)

// bad - returns a DenseMatrix storing objects
def mkDenseMatrix[V: Scalar] = DenseMatrix.zeros(10, 10)

// good - @specialized chaining makes sure that the optimized sub-type is instantiated
def mkDenseMatrix[@specialized(Int, Long, Float, Double) V: Scalar] = DenseMatrix.zeros(10, 10)

// some function with specialized type K
def foo[@specialized(Int, Long) K](k: K): K = k
// wasted specialization on Double
def bar[@specialized(Int, Long, Double) K(k: K): K = foo(k)
```

As a concrete example, here is real code from the scalala source:

```scala
implicit def canSliceTensor[K1, K2, V:Scalar] =
new CanSliceTensor[Tensor[K1,V], K1, K2, Tensor[K2,V]] {
  override def apply(from : Tensor[K1,V], keymap : scala.collection.Map[K2,K1]) =
    new TensorSlice.FromKeyMap[K1, K2, V, Tensor[K1,V]](from, keymap);
}
```

This typechecks and runs. However, `TensorSlice.FromKeyMap` ultimately extends `TensorSlice`, introduced as:

```scala
trait TensorSlice
[@specialized(Int,Long) K1, @specialized(Int,Long) K2,
 @specialized(Int,Long,Float,Double,Boolean) V, +Coll <: Tensor[K1, V]]
```

So, the entire path from `canSliceTensor` to `TensorSlice` needs to be `@specialized`, or calls to `canSlicetensor` will result in boxing.

```scala
```