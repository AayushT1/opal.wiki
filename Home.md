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

##7. changed "next" functions in some files.
1. In the file Ref2List.scala : in the method "override def iterator: RefIterator[T] = {", i changed  "def next: T = {" to  "def next(): T = {".
2. In the file UIDSet.scala : in the method " def iterator: RefIterator[T] = new RefIterator[T] {", i´changed "def next: T = {" to "def next(): T = {" 
3. In the file UIDTrieSet.scala: in the methid "override def iterator: RefIterator[T] = new RefIterator[T] {", changed "def next: T = {" to "def next(): T = {".
