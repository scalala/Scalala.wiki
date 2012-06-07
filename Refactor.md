# Purpose

Questions are scattered throughout this, and I'll bold them.

Scalala got a big redesign about two years ago(?) when @dramage basically completely rewrote 90% of the package. The new approach was for the most part cleaner, with better separation and better code reuse. Since then, development has ground to almost a complete halt, for a variety of reasons. In particulary, DanR seems to be basically gone, so he needs to be written off, for now.

In retrospect, I think, a lot of mistakes were made in this refactoring. I'm going to rattle them off as they occur to me.

1. Pretty mundane, but the very first code drop of the new refactoring was labeled 1.0.0-RC1. This was a more or less complete rewrite of 0.4, and the code wasn't tested at all before the code drop. So now we're up against the 1.0.0 wall with a code base that really isn't very mature. 
1. A lot of features were lost in the initial rewrite, which is fine, but more importantly...
1. Performance was and continues to be abysmal. The are several reasons for this.
  * DanR made a big bet on specialization working, but especially early on it just didn't. It still is pretty fragile, and it's hard to know if it's working.
  * The reorg depends a lot on implicits, and Dan went out of his way to make it possible to write a very small amount of code and have operators just work. Unfortunately, the defaults are extraordinarily slow, and the way implicit resolution works sometimes leads to the slow path being used when the fast path ought to be available.

# Reorganization Principles

At a high level, I think four things need to happen. There are implicit other things that need to happen, like much higher test coverage, but I'm leaving that stuff out for now. I'll provide more detail in subsequent subsections.

First, I want to separate linear algebra and numerics from plotting. The core of scalala should be as light weight as possible, depending only on libraries needed to do actual numeric work. There should be a way to have a tiny jar if you just want to crunch numbers.

Second, we need to delete most of the tensor hierarchy. There's a lot of unnecessary depth that doesn't make a lot of sense. We can use typeclasses to do what a lot of the hierarchy is trying to do.

Third, we need to remove or sequester almost all defaults so that a user has to know they're asking for something suboptimal. As a linear algebra library, it should always be obvious when you're doing something slow. In fact, it should be extremely hard to do something slow at all.

Fourth, we should organize operators around something a little closer to either established numeric or mathematical organization. That is, I'm inclined to say that we should not have separate operator implicits, but instead a VectorSpace implicit or a Blas1 implicit, or something.

## Project level reorganization

The simplest thing that needs to happen is the separation of linear algebra and numerics into its own chunk. I alway want to drop support for 2.8, if that's ok, so that we can get rid of a few deprecation warnings in the 2.9 build. 

**More broadly, I'm not sure what to do about the 1.0.0 wall.** Do we just just move past 1.0 and accept it as a mistake? Do we keep generating RC's even though presumably things are not in fact release candidates? Do we go back to 0.5 or 0.6? 

This concern also dovetails with IP issues. DanR holds the copyright, but he's not involved any more. He also holds rights to scala.la and more generally the name. **Do we fork and rename?** Also, DanR has indicated his willingness to switch to the Apache license from LGPL. Can we just relicense, given that email?

Another possibility is to merge some or all of the modules from ScalaNLP into one mega project (with lots of little modules). ScalaNLP is mostly machine learning at this point, and it might just make sense to merge the efforts, especially if I'm (@dlwh) going to be the point person. This would, I think, necessitate a new name.

## The current tensor hierarchy

As a refresher, there are basically 5 kinds of concrete objects in Scalala right now: DenseVectors, SparseVectors, DenseMatrices, Counter1, and Counter2. Counter1 and Counter2 are so called "open-domain" Tensors that allow you to add new elements to the index set as you see them. They're extremely useful in Natural Language Processing.

The hierarchy is too deep right now, which contributes to making specialization unhappy and just a general feeling of code bloat. The path to AnyRef from DenseVectorCol is as follows: `DenseVectorCol <: DenseVector <:  Vector <: Tensor1 <: Tensor <:  TensorLike <: {NumericOps, DomainFunction <: PartialFunction <: Function1} <: AnyRef`. There are a few other implementation traits dangling, but those are ok. Also, there are mutable/immutable variants everywhere. I'm not sure if they're worth it.

DomainFunction is never used in the entire implementation of Scalala, so it's easy pickings to remove. I'm also not sure that Tensor1 is a useful trait to have, because the differences between it, Tensor2, and plain old Tensor can be expressed through implicits.

On another note, DenseVectorCol also has a sibling DenseVectorRow. I think this a bit of over-engineering, and as far as I can tell its only purpose is to allow `v.t * v` to be a scalar, instead of a Matrix. (We also have `v dot v`). Instead, if all Vectors are column vectors and `.t` always gives a matrix, we're able to delete hundreds of lines of code at the expense of people having to rewrite `v.t * v` as `v dot v`.

## Proposed new hierarchy

It turns out that for my own generic code, I've found that NumericOps despite its horrible name is actually the best root trait to use. It defines methods for all the operator stuff, and it's generic enough to be used with things that non-mathematicians don't usually think of as vectors, but are: functions, kernel spaces, even scalars. The proposal then is to make some version of it the root of the Tensor hierarchy.
This gives a trait like:

    trait NumericOps[+This] {
      def +[That, Result](x: V)(implicit blas: Blas1[This, That, Result])
      def -[That, Result](x: V)(implicit blas: Blas1[This, That, Result])

      def *[That, Result](x: V)(implicit blas: Blas2[This, That, Result])
      def *=[That]](x: V)(implicit blas: MutableBlas2[This, That])

      // etc
    }

To a mathematician, NumericOps should probably be called Vector, and the class we call Vector should be called... EuclideanVector? Or something. But, it seems like a mistake to do that, so I'm not sure what to call the root of the hiearchy. Until I hear a better proposal, I'm going to continue calling it NumericOps. **What should we name this class?**

Also note that this trait doesn't have a distinct BinaryOp[This, Op, That, Result] for each kind of trait. While the flexibility allowed is admirable, I'm not sure it's worthwhile. In particular, it makes generic code much harder to write: you have to specify each distinct operation you want to allow, when generally if you can get one you can get all of them. Blas may not be the right name for this. Blas1 could be written "VectorSpace" or "InnerProductSpace", but I'm not sure what to call Blas2, which is supposed to allow matrix multiply. We'll probably need a few extra capabilities traits (like Solve), but for the most part we can probably just group the operators.

From there, we have Tensor, which is supposed to represent objects with an iterable index set/domain. It's similar to its current implementation.

Tensor2/Tensor1 can probably be removed.

There is then Counter1/Counter2. Counter1 is just a wrapper around a HashMap[K,V], while Counter2 is a wrapper around HashMap[K1, HashMap[K2, V]]. That is, it's a compressed row storage matrix with a sparse vector backed by a map that allows arbitrary key types. (Actually I would like to make a CRSTensor type that can hold arbitrary row types, but that's for later)

Finally, Matrix and Vector. For these (at least Vector) I want to introduce an implementation trait Storage that manages how one goes from an integer index to the actual underlying value. The trait looks like:

    trait Storage[@specialized(Int,Double) Elem] {
      // raw access to underlying array. Each storage maintains its own invariants
      def data: Array[Elem]
      def apply(i: Int): Elem
      def update(i: Int, v: Elem)

      // logical size
      def size: Int
      // how many elements are actaully being stored
      def activeSize: Int
      def valueAt(i: Int): Elem
      def indexAt(i: Int): Int
      def isActive(i: Int):Boolean
      def allVisitableIndicesActive:Boolean
    }

The available implementations for now are Dense, Sparse, and Hash. Sparse is a binary-search array, Hash is an open addressing scheme using linear probing, or maybe quadratic probing if we can show a use case for that. 

Vector knows about the kind of storage it has, an offset, a logical length, and a stride. These operands support views. Unlike the current implementation of Vectors, all of this logic can be localized. It looks like something like

    trait Vector[Elem] extends VectorLike[Vector[Elem], Elem, Storage[Elem]] with NumericOps[Vector[Elem]] {
      def length: Int
      def offset: Int
      def stride: Int

      final def apply(i: Int) = {
        require(i < length)
        val index = offset + i * stride
        storage(index)
      }

      // etc.
    }

    trait VectorLike[+Self, Elem, +Stor<:Storage[Elem]] { (this: Self) =>
      def storage: Stor

      // ...
    }

    class DenseVector[Elem](...) extends Vector[Elem] with VectorLike[DenseVector[Elem], Elem, DenseStorage[Elem]] {
      // ..

    }


At least some Matrices will use storage, though this storage-only setup precludes CCS and CRS type matrices, so there will probably have to be a StorageMatrix along with a more generic Matrix type. 

**I'm sure I'm missing some difficulties here.** What are they?

One minor thing I want to support is non-zero default values for Sparse and Hash storage, but that might be more trouble than it's worth.

## Type classes and operators

As I already mentioned, the main thing to do here is to remove all default implementations from all tensors, and to group the operators into logical groups. For the former, default implementations tend to be found by implicit resolution when they're not wanted, and they're horrifically slow. Moreover, they can give the implementor a false sense of being more done than s/he is, since tests will pass even if the operations are pessimized. There are many operations that I found were not actually implemented only in real code, because that's where I noticed runtime.

As for the new implicit groups, I'm tentatively calling these Blas1, Blas2, MutableBlas1, and MutableBlas2. Blas1 handles dot products, addition, subtraction, and scalar operations. Blas2 handles multiplication and maybe solve. Mutable just adds destructive variants.

There also needs to be an implicit for Transpose, and probably a few others.

**One issue that I haven't resolved yet** is how to handle the double dispatch. We want to get static types right (i.e. DV + DV = DV, SV + SV = SV, DV + SV = DV). The best I've come up with is to have Blas objects arranged in a "dynamic hierarchy" forming a kind of registry. Each Blas object has a parent. For instance, the Blas[DV,DV] object would have Blas[Vector,Vector] as a parent, and it would register its arguments with the parent object dynamically. I'm not that happy with this solution, but I'm not sure what else we can do. I want to be able to allow users to add new Vectors, etc. and also to use different implementations of Blas... This last might be optional, since they can just define their own vector type, if they want.

# What else?

Thoughts, comments, revisions?
