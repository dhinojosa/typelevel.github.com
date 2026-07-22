# Introduction to Typelevel

TODO: Welcome Banner
TODO: Start small and build up by composing
TODO: Did I even talk about immutability?

## What is Typelevel?

### Community and Philosophy

### Overview of the ecosystem

## The Typelevel Code of Conduct

The Typelevel Code of Conduct is an important cornerstone to our community.

## Data Types

Types are an essential part of Scala, and they are central to the philosophy of Typelevel. If you think back to your professor or teacher in mathematics and physics, they would tell you to "label your work". A value of `10` could represent ten meters, ten seconds, ten kilograms, or ten meters per second. The labels provided context and helped verify that your calculations were correct. If you expected a result in meters per second but instead arrived at kilometers, the labels immediately indicated that something had gone wrong.

Programming follows the same principle. Rather than relying on comments or variable names to describe what a value represents, we use types. A type gives meaning to a value, defines which values are valid, and determines which operations make sense. This philosophy is at the heart of the Typelevel ecosystem.

The Scala Language already has its own types, like `List`, `Int`, `String`. Typelevel's libraries can take it even further.

We start with a simple example, power:

```scala
scala> val loadKw = 1.2
loadKw: Double = 1.2

scala> val energyMwh = 24.2
energyMwh: Double = 24.2

scala> val sumKw = loadKw + energyMwh
sumKw: Double = 25.4
```

In the above example, what stops us from doing this if we just use plain numbers? One is a Kilowatt, the other is Megawatt Per Hour, and we were attempting to add two numbers that really shouldn't be added together. Using raw numbers like this is a code smell called _primitive obsession_. We are obsessing over `Double` in this case for everything! This is why we have to show our work with labels in our math and physics homework, the same goes for our programming language. A better option is to use a wrapper around the number; this is called a _value object_

```scala
scala> val load1: Power = Kilowatts(12)
load1: squants.energy.Power = 12.0 kW

scala> val load2: Power = Megawatts(0.023)
load2: squants.energy.Power = 0.023 MW

scala> val sum = load1 + load2
sum: squants.energy.Power = 35.0 kW

scala> sum == Kilowatts(35)
res0: Boolean = true

scala> sum == Megawatts(0.035) // comparisons automatically convert scale
res1: Boolean = true
```

Now, our `load1` and our `load2` can be added eventhough one is a `Kilowatt` and one is `Megawatt` the addition method `+`, which belongs to `Power` can add them together correctly, we can even assert that the values can be determined to be equal to one another. This provides you the programmer with an extra layer of verification. Ensuring that the types match can go a long way to help you determine if the program is correct. The example that we just showed is one of Typelevel's project called [Typelevel Squants](https://github.com/typelevel/squants)

We have another word for this, representational types. Meaning the type we create represents something concrete. Let's take, for example, a list that will never be empty. If we were to tell you that a list that I give will never be empty, the best way to convey that to is with a type. It just so happens that we have one too; in one of our core projects, [Typelevel Cats](https://github.com/typelevel/cats), we have data-types that represent just that. Here is an example called `NonEmptyList`, which, you guessed means it is a list, but a list that can never be empty. 

```scala
import cats.data.NonEmptyList
def average(xs: NonEmptyList[Int]): Double = {
  xs.reduceLeft(_+_) / xs.length.toDouble
}
```

In the above, we see the type `NonEmptyList`. How it was programmed is that it can never allow a list to create empty, and if you remove elements, it will never return a `NonEmptyList`. 

Let's look at the API. `append` is a method in the `NonEmptyList` class. In the following example, I can add an element to a `NonEmptyList` and I would get a `NonEmptyList`, makes sense. I am doing nothing that would change that representation.

```scala
def append[AA >: A](a: AA): NonEmptyList[AA]
```

There is another method `filter`, which removes elements that meets a condition. Notice the return type, it's not a `NonEmptyList`, it's a `List`. That tells the programmer that this can return a regular list, a list that has the potential to be empty. 

```
def filter(p: (A) => Boolean): List[A]
```

We have another term that we use quite a bit, _"Making illegal states unrepresentable"_. Let's think about a person's age, what would say a person’s age should be? Above `0`? Under `120`? There is a constraint there, if we create a type, `Age` we can constrain some rules that an `HumanAge` can only be between valid numbers.

```scala
case class HumanAge(value:Int) {
   require(value >= 0 && value <=120, "A human's age can only be between and including 0 and 120")
}

val yodasAge = HumanAge(800)
```
In the above, we have determined that `yoda` is not human since his age if far greater than a human is able to live.

Richer types reduce the number of mistakes a program can make. Instead of relying on documentation, comments, or runtime checks, the compiler helps ensure that values satisfy their constraints before the program ever runs. This philosophy of using types to model the problem domain as accurately as possible is one of the defining characteristics of the Typelevel ecosystem.

### Transforming Data

#### `map`

We have many containers in Scala and in Typelevel, each of those containers we can apply a function that manipulates the value or values in that container and get another container. That method is called `map` and `map` applies a function to all values or value in the container. Let's take a `List`

```scala
scala> val result = List(1,2,3,4).map(x => x * 3) 
val result: List[Int] = List(3, 6, 9, 12)
```

Another container is `Option` is we apply a `map` we can change the value

```scala
scala> val result = Option(2).map(x => x * 3)
val result: Option[Int] = Some(6)
```

Here we see an `Option` with `6`, but wait, what is `Some`? `Some` is one of the children of `Option`, along with its sibling `None`. There are many types in Scala and in the Typelevel stack that are structured this way where the parent and its children are defined as a unit, and there a no classes that extend the family. They are called `sealed` types or, if we get nerdy for a bit, an _algebraic data type_. Think of it as a closed family, here is how it is defined. I took the liberty to simplify what it looks like.

```scala
sealed abstract class Option[+A] {}
final case class Some[+A](value: A) extends Option[A] {}
case object None extends Option[Nothing] {}
```

#### `filter`

Filter can be used to "filter out values" that meet a predicate, which is a function that only returns `true` or `false

```scala
scala> val result = List(1,2,3,4,5).filter(x => x % 2 == 0)
val result: List[Int] = List(2, 4)
```

It becomes interesting when we apply it to an `Option`. If the predicate resolves to `true`, then the value is maintained. 

```scala
scala> val result = Option(4).filter(x => x % 2 == 0)
val result: Option[Int] = Some(4)
```

If it is false, the `Option` becomes `None`

```scala
scala> val result = Option(3).filter(x => x % 2 == 0)
val result: Option[Int] = None
```

#### `flatMap`

`flatMap` becomes an essential function in everything we do at Scala and at Typelevel. `flatMap` does many wonderful things, one is that it explodes values. In the following example notice that for every value it creates a new collection, the signature for `flatMap` for a `List` is `flatMap(A => List[A])` meaning that every item must reproduce many items; after it creates multiples, it must flatten them.

```scala
scala> val mapped = List(1,2,3).map(x => List(-x, x, x+1))
val mapped: List[List[Int]] = List(List(-1, 1, 2), List(-2, 2, 3), List(-3, 3, 4))
```

If we flatten a `List` of a `List`, we will get a list with all the values being on one single list

```scala
val result = mapped.flatten
val result: List[Int] = List(-1, 1, 2, -2, 2, 3, -3, 3, 4)
```

Combining the `map` and `flatten` gives us `flatMap` so we don't have to do two separate steps, `map` and `flatten`

```scala
val result = List(1,2,3).flatMap(x => List(-x, x, x+1))
val result: List[Int] = List(-1, 1, 2, -2, 2, 3, -3, 3, 4)
```

Another fascinating characteristic is that it composes our containers if one container has a value and another container has a value, and we would like to interweave the values it contains together without taking them out of the container. 

For this example, we will use an `Option`

```scala
scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> o1.flatMap(x => o2.map(y => x + y))
val res0: Option[Int] = Some(5)
```

Stare at the last statement a bit, I only included two `Option`s here, `o1`, and `o2` but notice we did not call `get` to remove the number and then take those numbers and put them in another container. I used a combination of `flatMap` and `map` to bring the contents of the containers together without too much work.

What would it look like if we chain another `Option`? Then this would need another `flatMap` to make it `flatMap`, `flatMap`, `map`

```scala
scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> val o3 = Option(1)
val o3: Option[Int] = Some(1)

scala> o1.flatMap(x => o2.flatMap(y => o3.map(z => x + y + z)))
val res2: Option[Int] = Some(6)
```

If we need four `Option`s to chain, then of course, we would need `flatMap`, `flatMap`, `flatMap`, `map`

```scala
scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> val o3 = Option(1)
val o3: Option[Int] = Some(1)

scala> val o4 = Option(4)
val o4: Option[Int] = Some(4)

scala> val result = o1.flatMap(x => o2.flatMap(y => o3.flatMap(z => o4.map(w => x + y + z + w))))
val result: Option[Int] = Some(10)
```

We can go on to infinite `flatMap`s with one `map` at the end

##### In Channel Errors

We know that there are two types or two children to an `Option`, we saw the `sealed` type earlier, `Some` and `None`. That means that `Option` has a built-in error type, `None`. Here is one of the best parts of using `flatMap`, if any of the elements in the chain is the "error" and in our case for `Option`, a `None`, then the whole thing will be a `None`. This is an "in-channel" error. 

TODO: Cowboy image?

Why? Well, we don't take too kindly to `try`/`catch` around these Typelevel parts. Kidding aside, we're serious. We have a wealth of types that handle errors, like `Try`, `Either` from the Scala standard library to some of our own in TypeLevel like `Validated`

```scala
scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> val o3 = Option.empty[Int]
val o3: Option[Int] = None

scala> val o4 = Option(4)
val o4: Option[Int] = Some(4)

scala> val result =  o1.flatMap(x => o2.flatMap(y => o3.flatMap(z => o4.map(w => x + y + z + w))))
val result: Option[Int] = None
```

#### for-comprehensions

Instead of writing obsessive a bunch of `flatMap`s with a `map` at the end we can use a for-comprehension. A for-comprehension is just a pretty way to do a bunch of `flatMap`s with a map. Let's start with the `Option` where there is no error.

```scala

scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> val o3 = Option(1)
val o3: Option[Int] = Some(1)

scala> val o4 = Option(4)
val o4: Option[Int] = Some(4)

scala> val result = for {
     |    x <- o1
     |    y <- o2
     |    z <- o3
     |    w <- o4 } yield (x + y + z + w)
val result: Option[Int] = Some(10)
```

What we see above are three `flatMap`s and a `map`, we just don't actually optically see it. In order for this to work, all the elements on the right `o1`, `o2`, `o3`, `o4` need to all be the same type, in our case `Option[Int]`. 

If you need to do some additional work, perhaps something that doesn't involve `Option[Int]` and you are in the middle of a for-comprehension, fear not; you can do a statement in the middle of the for-comprehension like the following `if` statement.

```scala
scala> def o1():Option[Int] = Option(3)

scala> def o2():Option[Int] = Option(2)

scala> def o3():Option[Int] = //mystery option
  
scala> val result = for {
     |    x <- o1()
     |    y <- o2()
     |    z <- o3()
     |    v = if(z > 5) 10 else 0
     |    w <- Option(v)
     | } yield (x + y + z + w)
val result: Option[Int] = Some(8)
```

In the above, we can see that we took a pit stop to make a decision based on `z` which came from `o3`. Remember when you use the arrow (`<-`) the right hand side of the arrow _must be the same exact type_ as all the other types in that same for-comprehension. In the sample above that would be Option for `o1`, `o2`, `o3`.

##### Filtering in a for-comprehension

While the above is an example of assigning a value to `v` so we can use it we can also use an `if` as `filter`. In the following example, we constrain the entire statement with the decision `if z % 2 = 0`. Since `z` will be `1` and `1` is not an even number the entire result will be `None`, the error channel.

```scala
scala> def o1(): Option[Int] = Option(3)

scala> def o2(): Option[Int] = Option(2)

scala> def o3(): Option[Int] = Option(1)

scala> val result = for {
     |   x <- o1()
     |   y <- o2()
     |   z <- o3()
     |   if z % 2 == 0
     | } yield x + y + z
val result: Option[Int] = None
```

TODO: Clean up the above
TODO: Include a filter
TODO: Review the pit-stop for-comprehension, maybe there is a better example
TODO: Run through grammarly

#### Method Design

In Functional Programming we follow some crucial principles of software engineering; one is that we start with functions that have a single purpose.

```scala
case class Latitude(value:Double)
case class Longitude(value:Double)
case class Fahrenheit(value:Double)
case class City(name:String, latitude: Latitude, longitude: Longitude)

def findClosestCityTo(lat:Latitude, long:Longitude):Future[City]
def getTemperature(city:City):Future[Fahrenheit]
```
There are many things going on in the above, one is the `case class`es. As we mentioned, we love value objects, and we like to use them to our benefit by having the compiler help us out. We have a lot of `Double` we would certainly love it we don't confuse them.

Another crucial thing that we love to do is start with simple methods that return either a single value, like `String`, `Double`, `Account`, `Employee`, etc. Or we like to return some with a context, `Future[Temperature]`, `List[Employee]`, `Option[CreditReport]`. These contextual objects represent a container that contains something, like `Future`, an asychronous computation that will inevitably return a temperature for us.

What's the point, though? We can then compose these simple functions do simple things into grander things through _composition_. Let's do some compositional examples.

```scala
val parseInt: String => Int =
  s => s.toInt

val isEven: Int => Boolean =
  n => n % 2 == 0

val explain: Boolean => String =
  b => if b then "That number is even" else "That number is odd"

val describeNumber: String => String =
  parseInt.andThen(isEven).andThen(explain)
  
scala> describeNumber("42")
val res0: String = That number
```

In the contrived, yet somewhat silly example, we are composing two methods to form a new one, using `andThen`. To use `andThen` the result type of one function should be parameter type of the next function.

If you are new to Scala, it is worth noting that `apply` is a function that you do not have to explicitly call. It is essentially our default method. In the above, we could've called `clean("  Hello  ")` instead.

There is another way to go about it and it is `compose`. `compose` uses the more mathematical route to join functions. Dust of your algebra caps and remember this function.

$$f(g(x)) = y$$  

$x$ would represent `"   Hello   "`, $g$ would represent `trim`, and $f$ would represent `upper` since we did `trim.andThen(upper)` in the previous example since $g$ should be applied first before $f$. So what would it look like with `compose`?


```scala
val trim:String => String = s => s.trim
val upper:String => String = s => s.toUpperCase
val clean:String => String = upper.compose(trim)

scala> clean.apply("  Hello ")
val res0: String = HELLO
```

Now, the 


#### a real world example

TODO: I really want to do `Applicative`

### Side Effects

A side effect is any observable interaction beyond returning a value. If a method changes the world, reads from the world, or depends on a hidden state, it is a side effect.

There are many side effects that you would gain a sixth of the moment you see them. 

| Side Effect         | Example                                  |
|---------------------|------------------------------------------|
| Console I/O         | `println(value)`                         |
| Updating state      | `this.total += amount`                   |
| Files and databases | `Files.write(...), repository.save(...)` |
| Network calls       | `httpClient.send(request)`               |
| Time                | `LocalDate.now(), Instant.now()`         |
| Randomness          | `UUID.randomUUID(), Random.nextInt()`    |
| Exceptions          | `throw new IllegalStateException(...)`   |

For example, the following `greet` method is one that is pure.

### Referential Transparency

Referential Transparency is a vital topic for functional programmers and Typelevel programmers alike. It is _an expression can be replaced with its evaluated value without altering the program's behavior_.  In the following example, we can replace the `addOne` calls with the value returned, and it would be the same thing without any extra behavior. In the following, the result of `addOne(41)` and the result of `addOne(42)` can be replaced by its evaluated value. Therefore, `result1` and `result2` are the same. 

```scala
def addOne(x: Int): Int = x + 1

val result1 = addOne(41) + addOne(42)
val result2 = 42 + 43
```

A term we regularly use to express this is _pure_. For an evaluation to be pure means that it:

1. Evaluates to a value
2. Does not perform side effects
3. Does not depend on a hidden or changing state

Here is some code that is **_not_** referentially transparent. This example comes from one of our favorite books, _the Red Book_, Functional Programming in Scala, Second Edition

```scala
scala> val x = new StringBuilder("Hello")
x: java.lang.StringBuilder = Hello
 
scala> val r1 = x.append(", World").toString
r1: java.lang.String = Hello, World
 
scala> val r2 = x.append(", World").toString
r2: java.lang.String = Hello, World, World   ```
```

What is sneaky in the above example, is that the value `x` is holding onto some _mutable_ state. By definition, a mutable state is never going to be referentially transparent. Consider another example of mutable state.

```scala
class Counter {
    var count = 0
    def increase():Unit = count = count + 1
    def decrease():Unit = count = count - 1
}
```

Running the above, each increase causes a different answer, this would not be referentially transparent since the state of the object changes.

```scala
scala> val counter = Counter()
val counter: Counter = Counter@4b61e97

scala> counter.increase()

scala> counter.increase()

scala> counter.count
val res0: Int = 2
```

A good question, of course, is "Why does it matter?" 

One reason would definitely be _it is easier to reason about_. Cognitively I don't have to think about all the different situations where a method is going to do something that I don't expect. Let's take a notorious example in Java that even seasoned programmers will often forget.

```java
import java.util.ArrayList;
import java.util.List;

var numbers = new ArrayList<Integer>(List.of(1, 2, 3));
numbers.addAll(List.of(4, 5));
```

There is a natural reaction to want to assign `numbers` to some value - we add numbers to an already existing list give me that list. But it doesn't work that way, `numbers` has mutated.

Python has the same situation. `numbers` here has mutated and extend returns `None`

```python
numbers = [1, 2, 3]

numbers.extend([4, 5])
numbers.extend([4, 5])
```

C# also has the same situation, `numbers` here is mutable

```csharp
var numbers = new List<int> { 1, 2, 3 };
numbers.AddRange(new[] { 4, 5 });
```

The C# Alternative would be 

Even our beloved Scala has collections that do the same like `ListBuffer`. 
```scala
import scala.collection.mutable.ListBuffer

val numbers = ListBuffer(1, 2, 3)

numbers.addAll(List(4, 5))
numbers.addAll(List(4, 5))
```

Alas, most Scala developers will steer clear of doing it like this, and instead prefer the standard way which is _referentially transparent_. Note that in the following `result1` and `result2` are the same and if we replace `numbers` with `List(1,2,3)`, we would end up with the same results.

```scala
val numbers = List(1, 2, 3)
val result1 = numbers ++ List(4,5)
val result2 = numbers ++ List(4,5) 
```

Referential Transparency is easier to compose. Referential Transparency is easier to reuse
What does Referential Transparency have to do with Side Effects?


Picking on Java out of love, again, `shuffle()` is another method in that can 

There is a software principle called Liskov Substitution Principle used in Object Oriented Programming which states that objects of a superclass should be replaceable with objects of its subclasses without breaking the application. Given a parent class or `trait` like `PaymentMethod`, it's children should implement the methods out of good faith, so that it can be substituted and we should not expect any surprises. 

```scala
trait PaymentMethod {
  def pay(amount: BigDecimal): PaymentResult
}

case class PaymentResult(successful: Boolean, message: String)
```

```scala
class CreditCardPayment extends PaymentMethod {
  override def pay(amount: BigDecimal): PaymentResult =
    PaymentResult(successful = true, s"Paid $$amount by credit card")
}

class PayPalPayment extends PaymentMethod {
  override def pay(amount: BigDecimal): PaymentResult =
    PaymentResult(successful = true, s"Paid $$amount by PayPal")
}

class BankTransferPayment extends PaymentMethod {
  override def pay(amount: BigDecimal): PaymentResult =
    PaymentResult(successful = true, s"Paid $$amount by bank transfer")
}
```

If we had the following child class `BadPayment`, this would break the intent of the parent class. But there are other violations other than throwing an exception – like creating a state change that isn't obviously clean, sending private information over a network, lying about the return type, changing or ignoring the meaning of the input, and just fundamentally getting things wrong. 

```scala
class BadPayment extends PaymentMethod {
  override def pay(amount: BigDecimal): PaymentResult =
    throw new UnsupportedOperationException("BadPayment cannot actually pay")
}
```

If you look at referential transparency we are taking that idea of Liskov Substitution Principle to even a stronger conclusion. We need guarantees to more than just subclasses. Everything should be substituted out of good faith. Every function's result should be substituted with it's result and not expect surprising results. That is referential transparency.

These principles also bear out another fundamental idea we have at Typelevel. Representational Types.

TODO: Tie in side effects.

### Representational Types

Good faith in code begins with names, but it is enforced by types. When we model our domain with precise types and defend those types with invariants - rules in the constructor or static method that forbid creation, we move trust out of comments and conventions and into the compiler and runtime boundaries of our program. Let's make up a simple example, a positive integer.

```scala
final case class PositiveAmount private (value: BigDecimal)

object PositiveAmount {
  def from(value: BigDecimal): Option[PositiveAmount] =
    if value > 0 then Some(PositiveAmount(value))
    else None
}
```

Our class name, is `PositiveAmount` and we mean that is you are using this type, we have a guarantee that the contents of this object are a positive amount. If something goes wrong, the compiler will let you know well in advance before running or deploying.

NOTE: A class is a concrete definition that describes how to construct values and what data or behavior those values have.
A type is a broader concept: it describes what values are allowed and what operations are valid for those values.

Another example that we have in Typelevel Cats is a collection appropriately named, `NonEmptyList`, which, you guessed it. Represents a list that can never be empty.

TODO: Move the Representational Types down here?

## Introducing `IO`

Up until now we stated we like doing things with immutability, representational types, referential transparency. One thing that sticks out is we haven't really covered how to ensure we have all that when side effects are concerned. After all, as you may have guessed, _a side effect is not referentially transparent_. If you print to the screen, that's a side effect. If it's unknown to the user that a side effect has occured we do not consider that honest.

One of the ways that we can make something like printing to a screen referentially transparent, is by making it lazy using a function and declaring the result in a type. Let's do our own so we can see the path we are going. In the following example, we will a _thunk_ is a function that returns an something but would never accept an argument. Rather than explicitly expect an empty parenthesis as an argument `()`, we will leave that out. This would be called a _by-name-parameter_ in Scala.

```scala
final case class NotYet(thunk: () => Unit) {
  def run(): Unit =
    thunk()
}
```

NOTE: As a reminder, `Unit` is synonymous with `void` in other language where we express that there is no return type.

When you create it, nothing runs, you have encapsulated the side effect 

```scala
val hello: NotYet =
  NotYet(() => println("Hello"))
```

Only when you run it with `run()` the side effect gets evaluated, not before. 

```scala
scala> hello.run()
"Hello"
```

Would this be referentially transparent? We can certainly exercise that idea by adding an `andThen` method on our `NotYet` and see what happens if we compose the two.

```scala
final case class NotYet(thunk: () => Unit) {
  def run(): Unit =
    thunk()
  def andThen(next: NotYet): NotYet =
    NotYet(() => {
        this.run()
        next.run()
    })
}
```

Combining two `NotYet` together we will get _just an object graph_

```scala
scala> NotYet(() => println("Hello"))
         .andThen(NotYet(() => println("World")))
val res5: NotYet = NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@478a9195)
```

Can we combine three? Yes

```scala
scala> NotYet(() => println("Hello"))
         .andThen(NotYet(() => println("World")))
         .andThen(NotYet(() => println("Let's Typelevel!")))
val res6: NotYet = NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@4e9492b6)
```

Let's stop here and come to an important point. All we are doing with `NotYet` is _suspending a side effect_. By putting it in suspense we can run by composing it with other function like we just did. These object graphs are an essential part of we do things at Typelevel.
We compose data and wire them together, and then wire that with something else. 

Another thing to notice is the following `NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@4e9492b6)` when running in the Scala REPL. This represents an object graph. Everything is data. The more you do this style of programming the more common you will notice that most of what we do is build objects upon objects until it is time to run.

Time to make a few adjustments, one, I am going to rename `run` to something with a bit of a warning, `runUnsafeSync`. This new terms means, I wish to `run` this object graph **but**, by doing so, we are warning our end user's that some side effects may occur. The `sync` represents that we are doing this on the same thread from where we are running.

```scala
final case class NotYet(thunk: () => Unit) {
  def runUnsafeSync(): Unit =
    thunk()
  def andThen(next: NotYet): NotYet =
    NotYet(() => {
        this.runUnsafeSync()
        next.runUnsafeSync()
    })
}
```

Running our application that we created, let's run it 

```scala
scala> NotYet(() => println("Hello"))
          .andThen(NotYet(() => println("World")))
          .andThen(NotYet(() => println("Let's Typelevel!")))
val res6: NotYet = NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@4e9492b6)
scala> res6.runUnsafeSync()
Hello
World
Let's Typelevel
```

The problem with `andThen` is that it is good when I want to throw away the first part and continue onto the second, or a third like in our `"Hello"`, `"World"`, `"Let's Typelevel"`. We did not need `Hello` to build `World`, and I didn't need `World` for `Let's Typelevel`. But what if we did. In the following example, let's throw two dice with `NotYet`.

First, `NotYet` was using `Unit` which returns nothing, let's parameterize this so we can choose any type. In the following `[A]` can mean anything - an `Int`, a `String`, a custom `Account`.

```scala
final case class NotYet[A](thunk: () => A) {
  def runUnsafeSync(): A =
    thunk()
  def andThen(next: NotYet[A]): NotYet[A] =
    NotYet(() => {
        this.runUnsafeSync()
        next.runUnsafeSync()
    })
}
```

Our previous `Hello`, `World`, `Let's Typelevel!` should still work even by making this flexible:

```scala
scala> NotYet(() => println("Hello")).andThen(NotYet(() => println("World"))).andThen(NotYet(() => println("Let's Typelevel!")))
val res8: NotYet[Unit] = NotYet(
  rs$line$20$NotYet$$Lambda/0x000001c001723678@2c0fd54c
)
```

But, we are moving over to dice, Dice are random or they should be, and such chaos can be put also into a function. It is a side effect.

```scala
val random = scala.util.Random
NotYet(() => Random.nextInt())
```

The issue now though is how do I take that number, and use it in another part of a chain, and on and on and on? Remember the println were just individual calls and we threw away the result of `Hello` because it returned `Unit` and really didn't need. Now, I need that number, and `andThen` will not cut it. Take your time with it.

TODO: An image of a game show or timer?

The answer is `flatMap`, and `map`. Remember previously that things are just a composition of those elements. Let's add it!

```scala
final case class NotYet[A](thunk: () => A) {
  def runUnsafeSync(): A =
    thunk()
  
  def andThen(next: NotYet[A]): NotYet[A] =
    NotYet(() => {
        this.runUnsafeSync()
        next.runUnsafeSync()
    })
  
  def map[B](f: A => B): NotYet[B] =
    NotYet(() => f(this.runUnsafeSync()))

  def flatMap[B](f: A => NotYet[B]): NotYet[B] =
    NotYet(() => f(this.runUnsafeSync()).runUnsafeSync()))  
}
```

I don't know about you, but between you and me, I think we have the makings of a new Typelevel project. Take a few minutes to really let this one sink in.

Let's roll the dice.

```scala
import scala.util.Random

val rollDie: NotYet[Int] =
  NotYet(() => Random.between(1, 7))
```

`rollDie` is just an object, nothing is happening we suspended the SIDE effect, we run it by calling `runUnsafeSync`

TODO: I think I went too far here and didn't describe what an effect is.
TODO: Show flatMap, map, and bring two dice together
TODO: SHow it in a for-comprehension
TODO: Keep rolling until we hit a `3`

TODO: Why is delaying important, why do we want to do all of this?


TODO: How do we loop with IO?

    * Describing effects instead of immediately performing them
    * Separating program description from execution
5. What Is an Effect?
    * Effects as data types that describe computations
    * IO as one example of an effect
6. Composition
    * Building larger programs from smaller ones
    * Composition with `map` and `flatMap`
7. Programs, Algebras, and Data
   * What is a program?
   * What is an algebra?
   * What does “everything is data” mean?
   * Water pipes, Air ducts, etc.
   * Everything is Data, if you println a program what does it look like?
8. Interpreters and Running Programs
   * What is an interpreter?
   * What does it mean to run a program?
   * Why this model leads to simpler, safer, and more testable applications
9. The Typelevel Ecosystem
   * Overview of the projects
   * Cats
   * Cats Effect
   * FS2
   * HTTP4s
   * Other ecosystem libraries
   * How the projects build upon one another
10. Exercises?
