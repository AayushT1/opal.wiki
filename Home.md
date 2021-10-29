Welcome to the opal wiki!
# ****Necessary changes for scala 2.13****#
currently working with scala 2.13.6. These are some changes i made.
## 1. Changed arrows ##
* changed → to ->
* changed ← to <-
* changed ⇒ to =>

## 2. Made some APIs of scala 2.13 available on scala 2.12 ##
i followed the instructions written on this page. https://github.com/scala/scala-collection-compat but i made a small change. i didnt use **import scala.collection.compat._** as it gave an error "cannot resolve symbol compat". so instead, i used **import scala.compat._** i found about it in this page https://dotty.epfl.ch/api/scala/compat.html . i also changed .to[List] to .to(List)
## 3. changed .next to .next()



## 4. added "-Wconf:cat=lint-multiarg-infix:silent" to scalac.options.local
i was getting an error "multiarg infix syntax looks like a tuple and will be deprecated" on multiple lines, and writing "-Wconf:cat=lint-multiarg-infix:silent" in scalac.options.local made it go away. https://github.com/http4s/http4s/issues/3719

## 5. changed .dequeue to .dequeue(), .pop to .pop()
## 6. changed some lines in the fileUIDSet.scala
1. changed "case _ => es + value" to "case _ => es.add(value)".
2. changed "case 2 => this + es.head + es.last" to "case 20=>(this + es.head).add(es.last)".
3. changed "case _ => this.foldLeft(es)(_ + _)" to "case _ => this.foldLeft(es)((x,y)=> x.add(y))".
4. changed "private[opalj] def +!(e: T): UIDSet[T] = this + e" to "private[opalj] def +!(e: T): UIDSet[T] = this.add(e)".

## 7. changed "next" functions to "next()" in some files.
1. In the file Ref2List.scala : in the method "override def iterator: RefIterator[T] = {", i changed  "def next: T = {" to  "def next(): T = {".
2. In the file UIDSet.scala : in the method " def iterator: RefIterator[T] = new RefIterator[T] {", i´changed "def next: T = {" to "def next(): T = {" 
3. In the file UIDTrieSet.scala: in the method "override def iterator: RefIterator[T] = new RefIterator[T] {", changed "def next: T = {" to "def next(): T = {".
4. In the file LongTrieSet.scala : changed "def next: Long = {" to "def next(): Long = {"
5. In the file LongList.scala : "changed "def next: Long = {" to "def next(): Long = {"
6. In the file LongLinkedTrieSet.scala : changed "override def next: Long = {" to "override def next(): Long = {".
7. In the file Long2List.scala : changed "def next: Long = {" to "def next(): Long = {".
8. In the file IntList.scala : changed "def next: Int = {" to "def next(): Int = {".
9. In the file IntArraySet.scala : changed "def next: Int = {" to "def next(): Int = {".
10. In the file Int2List.scala : changed "def next: Int = {" to "def next(): Int = {".
11. In the file LongIterator.scala : changed "override def next(): Long = {" to "override def next: Long = {".
12. In the file RefIterator.scala : changed "def next: (T, X) = (self.next(), that.next())" to "def next(): (T, X) = (self.next(), that.next())".
13. In the file RefIterator.scala : changed "def next: (T, Int) = { val ret = (self.next(), idx); idx += 1; ret }" to "def next(): (T, Int) = { val ret = (self.next(), idx); idx += 1; ret }".

## 8. changed "if(isEmpty)" to "if(this.empty)" in the file Chain.scala
In the method "private[opalj] def copy[X >: T](): (Chain[X], :&:[X]) = {" , changed if(isEmpty) to if(this.isEmpty)

## 9. removed brackets in one file
In the file ConstArray.scala, there was an error with the line while (thisIt.hasNext && thisIt() == thatIt()) { /*continue*/ }. The error went away when i removed the brackets from thisIt() and thatIt().

## 10. changed import statement
In the file MethodDescriptor.scala, i changed "import scala.collection.Seq" to "import scala.collection.immutable.Seq". 
@migration("scala.Seq is now scala.collection.immutable.Seq instead of scala.collection.Seq", "2.13.0")

## 11. changed TraversableOnce to IterableOnce and FilterMonadic to With Filter.
In file Chain.scala, i changed <br /> <br />
"sealed trait Chain[@specialized(Int) +T] <br />
    extends TraversableOnce[T] <br />
    with  FilterMonadic[T, Chain[T]] <br />
    with Serializable { self =>" <br /> <br />
to <br /> <br />
"sealed trait Chain[@specialized(Int) +T] <br />
    extends WithFilter[T, Chain[T]] <br />
    with IterableOnce[T] <br />
    with Serializable { self =>" <br /> <br />

Then i also added 'import scala.collection.WithFilter'.<br />
https://www.scala-lang.org/api/2.13.3/scala/collection/WithFilter.html <br /> <br />
@deprecated("Use IterableOnce instead of TraversableOnce", "2.13.0")

## 12. changed CanBuildFrom to BuildFrom
 In the file UIDSet.scala, i changed<br />
```
implicit def canBuildFrom[T <: UID]: CanBuildFrom[UIDSet[_], T, UIDSet[T]] = {
        new CanBuildFrom[UIDSet[_], T, UIDSet[T]] {
            override def apply(from: UIDSet[_]): UIDSetBuilder[T] = newBuilder[T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }

    def canBuildUIDSet[T <: UID]: CanBuildFrom[Any, T, UIDSet[T]] = {
        new CanBuildFrom[Any, T, UIDSet[T]] {
            override def apply(from: Any): UIDSetBuilder[T] =newBuilder[T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }
```
 <br /> to <br />
```
implicit def buildFrom[T <: UID]: BuildFrom[UIDSet[_], T, UIDSet[T]] = {
        new BuildFrom[UIDSet[_], T, UIDSet[T]] {
            override def apply(from: UIDSet[_]): UIDSetBuilder[T] = newBuilder[T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }

    def buildUIDSet[T <: UID]: BuildFrom[Any, T, UIDSet[T]] = {
        new BuildFrom[Any, T, UIDSet[T]] {
            override def apply(from: Any): UIDSetBuilder[T] =newBuilder[T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }
```
@deprecated("Use scala.collection.BuildFrom instead of CanBuildFrom", "2.13.0")<br />
i also added "import scala.collection.BuildFrom", and removed "import scala.collection.generic.CanBuildFrom". <br />
There is still an error here. the newBuilder[T] must be fixed. 

## 13. changed .view to .view.slice
In the file ArrayMap.scala : In the function "override def equals(other: Any): Boolean = {" i changed 
```
(thatData.view(thisLength, thatLength).forall { _ eq null })
```
<br /> to <br /> 
```
thatData.view.slice(thisLength, thatLength).forall { _ eq null }
```
<br /> and <br /> 
```
(thisData.view(thatLength, thisLength).forall { _ eq null })
```
<br /> to <br /> 
```
thatData.view.slice(thisLength, thatLength).forall { _ eq null }
```
@deprecated("Use .view.slice(from, until) instead of .view(from, until)", "2.13.0")

## 14. changed canBuildFrom to buildFrom
In the file ConstArray.scala, i changed 
```
implicit def canBuildFrom[T <: AnyRef]: CanBuildFrom[ConstArray[_ <: AnyRef], T, ConstArray[T]] = {
        new CanBuildFrom[ConstArray[_], T, ConstArray[T]] {
            def apply(): Builder[T, ConstArray[T]] = newBuilder[T]()
            def apply(from: ConstArray[_]): Builder[T, ConstArray[T]] = newBuilder[T](from.size)
        }
    }
```
<br /> to <br />
```
implicit def buildFrom[T <: AnyRef]: BuildFrom[ConstArray[_ <: AnyRef], T, ConstArray[T]] = {
        new BuildFrom[ConstArray[_], T, ConstArray[T]] {
            def apply(): Builder[T, ConstArray[T]] = newBuilder[T]()
            def apply(from: ConstArray[_]): Builder[T, ConstArray[T]] = newBuilder[T](from.size)
        }
    }
```
## 15. changed some depreciated functions in file Chain.scala
i changed GenTraversableOnce to IterableOnce, stream to LazyList,Traversable to Iterable, GenIterable to Iterable, CanBuildFrom to BuildFrom, .toStream to .to(LazyList)
## 16. removed .seq  and added import in file Chain.scala
changed "b ++= f(t).seq" to " b ++= f(t)". <br />
added import scala.collection.mutable
## 17. changed .mapValues(f)
i changed .mapValues(f) to .view.mapValues(f).toMap <br />
@deprecated("Use .view.mapValues(f). A future version will include a strict version of this method (for now, .view.mapValues(f).toMap).", "2.13.0")
## 18. changed Traversable to Iterable, and TraversableOnce to IterableOnce
i changed all Traversable to Iterable, and TraversableOnce to IterableOnce. then added the following two import lines: <br />
import scala.collection.Iterable <br />
import scala.collection.IterableOnce.
## 19. changed foldLeft to iterator.foldLeft
In the file IntSet.scala, i changed <br />
```
final def ++(that: TraversableOnce[Int]): T = that.foldLeft(this)(_ + _)
```
<br /> to <br />
```  
  final def ++(that: IterableOnce[Int]): T = that.iterator.foldLeft(this)(_ + _)
```
And also in the file IntArrayStack.scala, i changed <br />
```
def fromSeq(seq: IterableOnce[Int]): IntArrayStack = {
        seq.foldLeft(new IntArrayStack(8))(_ += _)
    }
```
to
```
def fromSeq(seq: IterableOnce[Int]): IntArrayStack = {
        seq.iterator.foldLeft(new IntArrayStack(8))(_ += _)
    }
```
## 20. changed .filter to .iterator.filter
in the file PropagationBasedCallGraphAnalysis.scala, i changed
```
newTypes.filter(_.isObjectType).foreach { instantiatedType =>
```
<br /> to <br />
```
newTypes.iterator.filter(_.isObjectType).foreach { instantiatedType =>
```
 @deprecated("Use .iterator.filter(...) instead", "2.13.0")
## 21. changed import statement
i changed 
```
import scala.collection.JavaConverters._
```
to
```
import scala.jdk.CollectionConverters._
```
@deprecated("Use `scala.jdk.CollectionConverters` instead", "2.13.0")

## 22. changed .toIterator 
i changed .toIterator to .iterator<br /> 
@deprecated("Use .iterator instead of .toIterator", "2.13.0") <br />

## 23. corrected the mistake of newBuilder in File ConstArray.scala (not completed yet)
changed 
```
implicit def buildFrom[T <: AnyRef]: BuildFrom[ConstArray[_ <: AnyRef], T, ConstArray[T]] = {
        new BuildFrom[ConstArray[_], T, ConstArray[T]] {
            def apply(): Builder[T, ConstArray[T]] = newBuilder[T]()
            def apply(from: ConstArray[_]): Builder[T, ConstArray[T]] = newBuilder[T](from.size)
        }
    }
```
to
```
implicit def buildFrom[T <: AnyRef]: BuildFrom[ConstArray[_ <: AnyRef], T, ConstArray[T]] = {
        new BuildFrom[ConstArray[_], T, ConstArray[T]] {
         //   def apply(): Builder[T, ConstArray[T]] = newBuilder()
           def newBuilder(from: ConstArray[_]): Builder[T, ConstArray[T]] = ConstArray.newBuilder[T]()

            override def fromSpecific(from: ConstArray[_])(it: IterableOnce[T]): ConstArray[T] = ???
        }
    }
```
need to replace ??? with a suitable type.

## 24. changed some things in method "flatMap" in Chain.scala (not sure if what i did was 100% accurate)
i changed 
```
override def flatMap[B, That](
            f: T => IterableOnce[B]
        )(
            implicit
            bf: BuildFrom[Chain[T], B, That]
        ): Chain = {
            val list = self
            val b = bf(list)
            var rest = list
            while (rest.nonEmpty) {
                val x = rest.head
                if (p(x)) b ++= f(x)
                rest = rest.tail
            }
            b.result()
        }
```
to
```
def flatMap[B,That](
            f: T => IterableOnce[B]
        )(
            implicit
            bf: BuildFrom[Chain[T], B, That]
        ): That = {
            val list = self
            val b = bf(list)
            var rest = list
            while (rest.nonEmpty) {
                val x = rest.head
                if (p(x)) b ++= f(x)
                rest = rest.tail
            }
            b.result()
        }
```
I am not sure if removing override brings unwanted changes in the code

## 25. changed SetLike to SetOps
in the file UIDSet.scala, i changed 
```
sealed abstract class UIDSet[T <: UID]
    extends scala.collection.immutable.Set[T]
    with scala.collection.SetLike[T, UIDSet[T]] { set =>
```
to
```
sealed abstract class UIDSet[T <: UID]
    extends scala.collection.immutable.Set[T]
    with scala.collection.SetOps[T, Set, UIDSet[T]] { set =>
```
SetLike no longer exists in scala 2.13.6 library.

## 26. made changes to method buildFrom in the file UIDSet.scala (not completed)
i changed 
```
implicit def buildFrom[T <: UID]: BuildFrom[UIDSet[_], T, UIDSet[T]] = {
        new BuildFrom[UIDSet[_], T, UIDSet[T]] {
            override def apply(from: UIDSet[_]): UIDSetBuilder[T] = newBuilder[UIDSet[T], T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }
```
to
```
implicit def buildFrom[T <: UID]: BuildFrom[UIDSet[_], T, UIDSet[T]] = {
        new BuildFrom[UIDSet[_], T, UIDSet[T]] {
            def newBuilder(from: UIDSet[_]):Builder[T,UIDSet[T]]=UIDSet.newBuilder[T]
            override def fromSpecific(from: UIDSet[_])(it: IterableOnce[T]): UIDSet[T] = ???
        }
    }
```
Still need to find out what to put instead of ???

## 27. made changes to method canBuildFrom in file IntArrayStack.scala(not completed yet)
i changed 
```
implicit def canBuildFrom: BuildFrom[IntArrayStack, Int, IntArrayStack] = {
        new BuildFrom[IntArrayStack, Int, IntArrayStack] {
            def apply(): mutable.Builder[Int, IntArrayStack] = newBuilder
            def apply(from: IntArrayStack): mutable.Builder[Int, IntArrayStack] = newBuilder()
        }
    }
```
to
```
implicit def canBuildFrom: BuildFrom[IntArrayStack, Int, IntArrayStack] = {
        new BuildFrom[IntArrayStack, Int, IntArrayStack] {

           // def apply(): mutable.Builder[Int, IntArrayStack] = newBuilder
            def newBuilder(from: IntArrayStack): mutable.Builder[Int,IntArrayStack]=IntArrayStack.newBuilder

            // def apply(from: IntArrayStack): mutable.Builder[Int, IntArrayStack] = newBuilder()
            override def fromSpecific(from: IntArrayStack)(it: IterableOnce[UByte]): IntArrayStack = ???
        }
    }
```
Still need to figure out what to put instead of ???

## 28. made changes to method canBuildFrom in the file RefArrayStack.scala(not completed yet)
i changed 
```
implicit def canBuildFrom[N >: Null <: AnyRef]: generic.CanBuildFrom[RefArrayStack[N], N, RefArrayStack[N]] = {
        new generic.CanBuildFrom[RefArrayStack[N], N, RefArrayStack[N]] {
            def apply(): mutable.Builder[N, RefArrayStack[N]] = newBuilder
            def apply(from: RefArrayStack[N]): mutable.Builder[N, RefArrayStack[N]] = newBuilder
        }
    }
```
to
```
implicit def canBuildFrom[N >: Null <: AnyRef]: BuildFrom[RefArrayStack[N], N, RefArrayStack[N]] = {
        new BuildFrom[RefArrayStack[N], N, RefArrayStack[N]] {
           // def apply(): mutable.Builder[N, RefArrayStack[N]] = newBuilder
            def newBuilder(from: RefArrayStack[N]): mutable.Builder[N,RefArrayStack[N]]=RefArrayStack.newBuilder[N]

            //def apply(from: RefArrayStack[N]): mutable.Builder[N, RefArrayStack[N]] = newBuilder
            override def fromSpecific(from: RefArrayStack[N])(it: IterableOnce[N]): RefArrayStack[N] = ???
        }
    }
```
Still need to find out what to put instead of ???

## 29. made changes to the method buildUIDSet in the file UIDSet.scala(not completed yet)
i changed 
```
def buildUIDSet[T <: UID]: BuildFrom[Any, T, UIDSet[T]] = {
        new BuildFrom[Any, T, UIDSet[T]] {
            override def apply(from: Any): UIDSetBuilder[T] = newBuilder[T]
            override def apply(): UIDSetBuilder[T] = newBuilder[T]
        }
    }
```
to
```
def buildUIDSet[T <: UID]: BuildFrom[Any, T, UIDSet[T]] = {
        new BuildFrom[Any, T, UIDSet[T]] {
          //  override def apply(from: Any): UIDSetBuilder[T] = newBuilder[T]
            def newBuilder(from: UIDSet[Any]):Builder[T,UIDSet[T]]=UIDSet.newBuilder[T]

            //override def apply(): UIDSetBuilder[T] = newBuilder[T]
            override def fromSpecific(from: Any)(it: IterableOnce[T]): UIDSet[T] = ???
        }
    }
```
Still need to figure out what to put instead of ???

## Errors that still exist
At the moment there are 31 errors in the code.
### 1. Import statements<br />
        Most of the errors  state that some import statements have not been used. For example: "import scala.compat._" in files IntSet.scala, RefIterator.scala, etc.
### 2. Compatible codes
        There are some codes that have not been compatible with 2.13.6 yet. For example: "IndexedSeqLike" . This doesn't exist in scala 2.13.6 anymore. I havent found its compatible counterpart. I think it could be IndexedSeqOps, but I'm not quite sure.

### 3.new Builder method in the file UIDSet.scala
        There is an error with the new Builder method in the file UIDSet.scala. The error says "private method newBuilder in <$anon: scala.collection.BuildFrom[Any,T,org.opalj.collection.immutable.UIDSet[T]]> is never used."

### 4. "import scala.collection.parallel.ExecutionContextTaskSupport"
        The error is that scala.collection.parallel doesn't exist in 2.13.6 anymore and there is also no ExecutionContextTaskSupport anymore. still need to find compatible code for that.
### 5. "parallelismLevel" in the file package.scala
         In the line "override def parallelismLevel: Int = NumberOfThreadsForCPUBoundTasks", there is an error saying "private method parallelismLevel in <$anon: <error>> is never used."
### 6. HashMap in Graph.scala
         In the line "val nToIndex = new HashMap[N, Int] { override def initialSize = size }", there is an error saying "inheritance from class HashMap in package mutable is deprecated (since 2.13.0): HashMap will be made final; use .withDefault for the common use case of computing a default value"
