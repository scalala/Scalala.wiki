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
def zeros[V](rows: Int, cols: Int)(implicit s: Scalar[V]) = {
  implicit val mf = implicitly[Scalar[V]].manifest;
  implicit val dv = implicitly[Scalar[V]].defaultArrayValue;

  val data = new Array[SparseVectorCol[V]](cols)
  var c = 0;
  while(c < cols) {
    data(c) = SparseVectorCol.zeros(rows)
    c = c + 1
  }
  new CCSMatrix[V](rows, cols, data)
}
```

This typechecks and runs. `CCSMatrix.zeros` creates some `SparseVectorCol` instances and a `CCSMatrix`, both of which are parameterised over `V`. At the time this code is compiled, it doesn't know the concrete type of V, so it has no choice but to instantiate `SparseVectorCol` and `CCSMatrix` for general objects, even if `V` happens to be a type for which these classes are specialised. To fix this, we need to ensure that the `zeros` method itself is specialized for `V`.


```scala
  def zeros[@specialized(Int, Long, Float, Double) V](rows: Int, cols: Int)(implicit s: Scalar[V]) = {
    implicit val mf = implicitly[Scalar[V]].manifest;
    implicit val dv = implicitly[Scalar[V]].defaultArrayValue;

    val data = new Array[SparseVectorCol[V]](cols)
    var c = 0;
    while(c < cols) {
      data(c) = SparseVectorCol.zeros(rows)
      c = c + 1
    }
    new CCSMatrix[V](rows, cols, data)
  }
```

Now the compiler will generate one version of this method for general objects (as before) and each of `Int`, `Long`, `Float`, `Double`. So, if you call `CCSMatrix.zeros` in a context that knows `V` is one of these four primitive types, it will use the version that is specialized for that, and in turn, produce `SparseVectorCol` and `CCSMatrix` instances specialized to that primitive type.