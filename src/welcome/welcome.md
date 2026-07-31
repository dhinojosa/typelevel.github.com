# Introduction to Typelevel

TODO: Welcome Banner

## What is Typelevel?

Typelevel is a non-profit organization dedicated to providing principled, type-safe, functional programming tools for
the Scala ecosystem. We are hyper-focused on functional programming and building a welcoming, inclusive community around
pure functional programming in Scala.

Our mission is to enable the creation of robust, maintainable software through functional programming. We
develop and maintain a suite of libraries that help you write safer, more composable, and more testable code.

### Community and Philosophy

At Typelevel, we believe that building great software goes hand in hand with building a great community. We are
committed to encouraging an inclusive, welcoming, and safe setting for everyone, without regard to their ethnicity or
experience level. Our community is founded on the principles of respect, kindness, and shared support.

We encourage collaboration, knowledge sharing, and mentorship. Whether you’re just commencing your functional programming
journey or you’re an experienced expert, there’s a place for you in the Typelevel community. We communicate primarily
through GitHub, Discord, and various community events and conferences.

Functional programming can appear intimidating at first, but our community is here to help you learn and grow. We believe in
teaching by example, providing extensive documentation, and offering considerate guidance to those learning these powerful
concepts.


## The Typelevel Code of Conduct

The Typelevel community rests upon a foundation of respect, inclusivity, and kindness. We believe that
everyone—regardless of their experience level, background, identity, or where they’re from deserves a welcoming and safe
space to learn, grow, and contribute.

We are committed to providing a harassment-free experience for everyone. We do not tolerate discrimination or harassment
of any kind. Whether you’re an experienced functional programming expert or simply beginning your journey into Scala and
type-level programming, you belong here.

Our [Code of Conduct](https://typelevel.org/code-of-conduct/) outlines the standards we hold ourselves to and the
behavior we expect from all community members. It applies to all Typelevel spaces, including repositories,
Discord channels, conferences, and any other community venues.

We encourage you to:

- Be kind and patient with others.
- Assume good intentions
- Give and accept constructive feedback gracefully.
- Respect different opinions and experiences.
- Help create a positive setting where all can thrive.

If you experience or witness behavior that violates our Code of Conduct, please don’t hesitate to report it. We take all
reports seriously and will reply promptly and appropriately.

Together, we’re building not just great software, but a group where everyone can participate fully and feel appreciated.

## Data Types

Types are an essential part of Scala and central to the philosophy of Typelevel. If you think back to your professor or teacher in mathematics and physics, they would tell you to “label your work”. A value of `10` could represent 10 meters, 10 seconds, 10 kilograms, or 10 meters per second. The labels provide context and help verify that your calculations are correct. If you expected a result in meters per second but instead got kilometers per second, the labels immediately indicated that something had gone wrong.

Programming follows the same principle. Rather than relying on comments or variable names to describe what a value represents, we use types. A type gives meaning to a value, defines which values are valid, and determines which operations make sense. This philosophy is at the heart of the Typelevel ecosystem.

The Scala Language already has its own types, such as `List`, `Int`, and `String`. Typelevel’s libraries can take it even further.
We start with a simple example, power:

```scala
scala> val loadKw = 1.2
loadKw: Double = 1.2

scala> val energyMwh = 24.2
energyMwh: Double = 24.2

scala> val sumKw = loadKw + energyMwh
sumKw: Double = 25.4
```

In the example above, what stops us from doing this when we use plain numbers? One is a Kilowatt, the other is Megawatt-Hours, and we were attempting to add two numbers that really shouldn’t be added together. Using raw numbers like this is a code smell called _primitive obsession_. We are obsessing over `Double` in this case for everything! This is why we have to show our work with labels in our math and physics homework; the same goes for our programming language. A better option is to use a wrapper around the number; this is called a _value object_.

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

Now, our `load1` and `load2` can be added even though one is a `Kilowatt` and the other is a `Megawatt`; the addition operator `+`, which belongs to `Power`, can add them together correctly. We can even assert that the values are equal. This provides you, the programmer, with an extra layer of verification. Making sure the types match can go a long way toward helping you determine whether the program is correct. The example that we just showed is one of Typelevel’s projects called [Typelevel Squants](https://github.com/typelevel/squants)

We have another word for this: _representational types_. Meaning the type we create represents something concrete. Let’s take, for example, a list that will never be empty. If I tell you that a list I give you will never be empty, the best way to convey that is with a type. It just so happens that we have one too; in one of our core projects, [Typelevel Cats](https://github.com/typelevel/cats), we have data types that represent just that. Here is an example called `NonEmptyList`, which, you guessed, means it is a list, but a list that can never be empty.

```scala
import cats.data.NonEmptyList
def average(xs: NonEmptyList[Int]): Double = {
  xs.reduceLeft(_+_) / xs.length.toDouble
}
```

In the above, we see the type `NonEmptyList`. It is designed so that a `NonEmptyList` can never be empty, and if you remove elements, it will never return an empty list.

Let’s look at the API. `append` is a method in the `NonEmptyList` class. In the following example, I can add an element to a NonEmptyList and get a `NonEmptyList`, which makes sense. I am doing nothing that would change that representation.

```scala
def append[AA >: A](a: AA): NonEmptyList[AA]
```

There is another method, `filter`, which removes elements that meet a condition. Notice the return type; it’s not a `NonEmptyList`, it’s a `List`. That tells the programmer that this can return a regular list, which may be empty.

```
def filter(p: (A) => Boolean): List[A]
```

We have another term that we use quite a bit: _“Making illegal states unrepresentable.”_ Let’s think about a person’s age: what would you say a person’s age should be? Above `0`? Under `120`? There is a constraint there: if we create a type, `Age`, we can constrain some rules so that a `HumanAge` can only be between valid numbers.

```scala
case class HumanAge(value:Int) {
   require(value >= 0 && value <=120, "A human's age can only be between and including 0 and 120")
}

val yodasAge = HumanAge(800)
```
In the above, we have determined that Yoda is not human, since his age is far greater than a human can live to.

Richer types reduce the number of mistakes a program can make. Instead of relying on documentation, comments, or runtime checks, the compiler helps ensure that data satisfy their requirements before the program ever runs. This philosophy of using types to model the problem domain as accurately as possible is a defining characteristic of the Typelevel ecosystem.

## Transforming Data

### `map`

We have many containers in Scala and in Typelevel; for each of those containers, we can apply a function that manipulates the value(s) in that container to produce another container. That method is called `map`, and `map` applies a function to all values in the container. Let’s take a `List`.

```scala
scala> val result = List(1,2,3,4).map(x => x * 3) 
val result: List[Int] = List(3, 6, 9, 12)
```

Another container is `Option`; if we apply a `map` to it, we can change its value, although we aren't changing anything. `map` creates a container and returns it to us.

```scala
scala> val result = Option(2).map(x => x * 3)
val result: Option[Int] = Some(6)
```

Here we see an `Option` with `6`, but wait, what is `Some`? Some is one of the children of `Option`, along with its sibling `None`. There are many types in Scala and in the Typelevel stack that are structured this way, where the parent and its children are defined as a unit, and no classes extend the family. They are called `sealed` types or, if we get nerdy for a bit, an _algebraic data type_. Think of it as a closed family; here is how it is defined. I simplified what it looks like.

```scala
sealed abstract class Option[+A] {}
final case class Some[+A](value: A) extends Option[A] {}
case object None extends Option[Nothing] {}
```

### `filter`

A filter can be used to “filter out values” that meet a predicate, a function that returns `true` or `false`.

```scala
scala> val result = List(1,2,3,4,5).filter(x => x % 2 == 0)
val result: List[Int] = List(2, 4)
```

It becomes interesting when we apply it to an `Option`. If the predicate resolves to `true`, then the value is maintained.

```scala
scala> val result = Option(4).filter(x => x % 2 == 0)
val result: Option[Int] = Some(4)
```

If it is false, the `Option` becomes `None`.

```scala
scala> val result = Option(3).filter(x => x % 2 == 0)
val result: Option[Int] = None
```

### `flatMap`

`flatMap` becomes an essential function in everything we do at Scala and at Typelevel. `flatMap` does many wonderful things; one of them is exploding values. In the following example, notice that for every value it creates a new collection; the signature for `flatMap` for a `List` is `flatMap(A => List[A])`, meaning that every item it may reproduce many items; after it creates multiples, it must flatten them.

```scala
scala> val mapped = List(1,2,3).map(x => List(-x, x, x+1))
val mapped: List[List[Int]] = List(List(-1, 1, 2), List(-2, 2, 3), List(-3, 3, 4))
```

If we flatten a `List` of `List`s, we get a single list containing all the values.

```scala
val result = mapped.flatten
val result: List[Int] = List(-1, 1, 2, -2, 2, 3, -3, 3, 4)
```

Combining the `map` and `flatten` gives us `flatMap`, so we don't have to do two separate steps, `map` and `flatten`

```scala
val result = List(1,2,3).flatMap(x => List(-x, x, x+1))
val result: List[Int] = List(-1, 1, 2, -2, 2, 3, -3, 3, 4)
```

Another fascinating characteristic is that it composes our containers: if one container has a value and another has a value, we can interweave their values without taking them out of their containers.

For this example, we will use an `Option`

```scala
scala> val o1 = Option(3)
val o1: Option[Int] = Some(3)

scala> val o2 = Option(2)
val o2: Option[Int] = Some(2)

scala> o1.flatMap(x => o2.map(y => x + y))
val res0: Option[Int] = Some(5)
```

Stare at the last statement a bit: I only included two `Option`s here, `o1` and `o2`, but notice we did not call get to remove the numbers and then put them in another container. I used a combination of `flatMap` and `map` to bring the contents of the containers together without too much work.

What would it look like if we chain another Option? Then this would need another `flatMap` to make it `flatMap`, `flatMap`, `map`.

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

If we need four `Option`s to chain, then of course, we would need `flatMap`, `flatMap`, `flatMap`, `map`.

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

We can go on to infinitely many `flatMap`s, with one `map` at the end.

#### In Channel Errors

We know that there are two children of an `Option`; we saw the `sealed` type earlier: `Some` and `None`. That means that `Option` has a built-in error type, `None`. Here is one of the best parts of using `flatMap`: if any of the elements in the chain is the “error” and, in our case for `Option`, a `None`, then the whole thing will be a `None`. This is an “in-channel” error.

TODO: Cowboy image?

Why? Well, we don’t take too kindly to `try`/`catch` around these Typelevel parts. Kidding aside, we’re serious. We have a wealth of types that handle errors, from `Try` and `Either` in the Scala standard library to some of our own in TypeLevel, like `Validated`.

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

Looking at the above, we see that in the presence of a single `None`, the whole evaluation will be a `None`.

#### for-comprehensions

Instead of writing a bunch of `flatMap`s obsessively with a `map` at the end, we can use a _for-comprehension_. A for-comprehension is just a pretty way to do a bunch of `flatMap`s with a `map`. Let’s start with the `Option` that has no error.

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

What we see above are three `flatMap`s and a `map`; we don’t actually see it optically. For this to work, all the elements on the right, `o1`, `o2`, `o3`, `o4`, need to be the same type; in our case, `Option[Int]`.

If you need to do some additional work, perhaps something that doesn’t involve `Option[Int]` and you are in the middle of a for-comprehension, fear not; you can do a statement in the middle of the for-comprehension like the following `if` statement.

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

In the above, we can see that we took a pit stop to make a decision based on `z`, which came from `o3`. Remember, when you use the arrow (`<-`), the right-hand side of the arrow must be the same type as all the other types in that same for-comprehension. In the sample above, that would be Option for `o1`, `o2`, `o3`, and not the `Int` that `if(z > 5) 10 else 0` resolves to.

#### Filtering in a for-comprehension

While the above is an example of assigning a value to `v` so we can use it, we can also use an `if` as a `filter`. In the following example, we constrain the entire statement with the decision if `z % 2 = 0`. Since `z` will be `1` and `1` is not an even number, the entire result will be `None`, the error channel.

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

## Method Design

In Functional Programming, we follow crucial principles of software engineering; one is to start with functions that have a single purpose.

```scala
case class Latitude(value:Double)
case class Longitude(value:Double)
case class Fahrenheit(value:Double)
case class City(name:String, latitude: Latitude, longitude: Longitude)

def findClosestCityTo(lat:Latitude, long:Longitude):Future[City]
def getTemperature(city:City):Future[Fahrenheit]
```

Many things are going on in the above; one is the `case class`es. As we mentioned, we love value objects and like to use them to our advantage by having the compiler help us out. We have a lot of `Double` values, and we would certainly love it if we didn’t confuse them.

An additional crucial thing we love to do is start with simple methods that return either a single value, such as `String`, `Double`, `Account`, or `Employee`, or something with context, such as `Future[Temperature]`, `List[Employee]`, or `Option[CreditReport]`. These contextual objects represent containers that hold something, like `Future`, an asynchronous computation that will inevitably return a temperature for us.

What’s the point, though? We can then compose these simple functions _into more complex ones_. Let’s do some compositional examples.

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

In this contrived, yet somewhat silly example, we compose two methods to form a new one using `andThen`. To use `andThen`, the result type of one function should be the parameter type of the next function.

If you are new to Scala, it is worth noting that apply is a function that you do not have to call explicitly. It is essentially our default method. In the above, we could’ve called `clean("  Hello  ")` instead.

There is another way to go about it, and it is `compose`. `compose` uses the more mathematical route to join functions. Dust off your algebra caps and remember this function?

$$f(g(x)) = y$$  

$x$ would represent `"   Hello   "`, $g$ would represent trim, and $f$ would represent upper since we did `trim.andThen(upper)` in the previous example since $g$ should be applied first before $f$. So what would it look like with `compose`?

```scala
val trim:String => String = s => s.trim
val upper:String => String = s => s.toUpperCase
val clean:String => String = upper.compose(trim)

scala> clean.apply("  Hello ")
val res0: String = HELLO
```

### Side Effects

A side effect is any observable interaction beyond the return of a value. If a method changes the world, reads from the world, or depends on a hidden state, it is a side effect.

There are many side effects that you would gain a sixth sense in the moment you see them.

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

```scala
def greet(name:String) = s"Hello, $name"
```

But the following method is not

```scala
def greetWithSideEffect(name:String) = {
   println("Apply the name")
   s"Hello, $name"
}
```

Having a side effect is not referentially transparent, which we will see next.

### Referential Transparency

Referential transparency matters to functional and Typelevel programmers. An expression allows you to replace it with its evaluated value without changing program behavior. The next example shows how you can replace `addOne` calls with their returned values without adding extra behavior. Here, you can replace the results of `addOne(41)` and `addOne(42)` with their evaluated values, which makes `result1` and `result2` the same.

```scala
def addOne(x: Int): Int = x + 1

val result1 = addOne(41) + addOne(42)
val result2 = 42 + 43
```

A term we regularly use to express this is pure. For an evaluation to be pure means that it:

1. Evaluates to a value
2. Does not perform side effects
3. Does not depend on a hidden or changing state

Here is some code that is **__not__** referentially transparent. This example comes from one of our favorite books, _the Red Book_, Functional Programming in Scala, Second Edition.

```scala
import java.lang
scala> val x = new lang.StringBuilder("Hello")
x: java.lang.StringBuilder = Hello
 
scala> val r1 = x.append(", World").toString
r1: java.lang.String = Hello, World
 
scala> val r2 = x.append(", World").toString
r2: java.lang.String = Hello, World, World   ```
```

What is sneaky in the above example is that the value x is holding onto some mutable state. By definition, mutable state is never referentially transparent. Consider another example of mutable state.

```scala
class Counter {
    var count = 0
    def increase():Unit = count = count + 1
    def decrease():Unit = count = count - 1
}
```

Running the above, each increase yields a different answer; this would not be referentially transparent, since the object's state changes.

```scala
scala> val counter = Counter()
val counter: Counter = Counter@4b61e97

scala> counter.increase()

scala> counter.increase()

scala> counter.count
val res0: Int = 2
```

A good question, of course, is "Why does it matter?" 

One reason is that it is _easier_ to reason about. Cognitively, I don’t have to think about all the different situations where a method is going to do something that I don’t expect. Let’s take a notorious example in Java that even seasoned programmers will often forget.

```java
import java.util.ArrayList;
import java.util.List;

var numbers = new ArrayList<Integer>(List.of(1, 2, 3));
numbers.addAll(List.of(4, 5));
```

There is a natural reaction to want to assign numbers to some value – we add numbers to an already existing list; give me that list. But it doesn’t work that way; `numbers` has mutated.

Python has the same situation. `numbers` here has mutated, and extend returns `None`

```python
numbers = [1, 2, 3]

numbers.extend([4, 5])
numbers.extend([4, 5])
```

C# also has the same; `numbers` here are mutable.

```csharp
var numbers = new List<int> { 1, 2, 3 };
numbers.AddRange(new[] { 4, 5 });
```

Even our beloved Scala has collections that do the same, like `ListBuffer`. 

```scala
import scala.collection.mutable.ListBuffer

val numbers = ListBuffer(1, 2, 3)

numbers.addAll(List(4, 5))
numbers.addAll(List(4, 5))
```

Alas, most Scala developers will steer clear of doing it this way and instead prefer the standard way, which is referentially transparent. Note that in the following, `result1` and `result2` are the same; if we replace the numbers with `List(1, 2, 3)`, we would get the same results.

```scala
val numbers = List(1, 2, 3)
val result1 = numbers ++ List(4,5)
val result2 = numbers ++ List(4,5) 
```

Referential Transparency is easier to compose. Referential Transparency is easier to reuse
What does Referential Transparency have to do with Side Effects?

Picking on Java out of love, again, `shuffle()` is another method in that can 

There is a software principle called the Liskov Substitution Principle in Object-Oriented Programming, which states that objects of a superclass should be replaceable with objects of its subclasses without breaking the application. Given a parent class or trait like `PaymentMethod`, its children should implement the methods in good faith, and we should not expect any surprises.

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

If we had the following child class, `BadPayment`, it would violate the intent of the parent class. But there are other violations other than throwing an exception – like creating a state change that isn’t obviously clean, sending private information over a network, lying about the return type, changing or ignoring the meaning of the input, and just fundamentally getting things wrong.

```scala
class BadPayment extends PaymentMethod {
  override def pay(amount: BigDecimal): PaymentResult =
    throw new UnsupportedOperationException("BadPayment cannot actually pay")
}
```

Referential transparency carries the spirit of the Liskov Substitution Principle beyond subclasses. Liskov asks implementations to honor their contracts; referential transparency asks expressions to honor their values. You can replace a function call with its result without changing the program’s behavior. That guarantee is referential transparency.

These principles also bear out another fundamental idea we have at Typelevel — representational Types.

TODO: Tie in side effects.

### Representational Types

Good faith in code begins with names, but types enforce it. When we model our domain with precise types and defend those types with invariants - rules in the constructor or static method that forbid creation. We move trust out of comments and conventions and into the compiler and runtime boundaries of our program. Let’s make up a simple example: a positive integer.

```scala
final case class PositiveAmount private (value: BigDecimal)

object PositiveAmount {
  def from(value: BigDecimal): Option[PositiveAmount] =
    if value > 0 then Some(PositiveAmount(value))
    else None
}
```

Our class name is `PositiveAmount`, and we mean that you are using this type; we have a guarantee that the contents of this object are a positive amount. If something goes wrong, the compiler will let you know well in advance, before you run or deploy.

> [!NOTE]
> A **class** is a concrete definition that describes how to construct values and what data or behavior those values have. A **type** is a more general concept: it describes which values are allowed and which operations are valid on those values.

Another example in Typelevel Cats is a collection appropriately named `NonEmptyList`, which, you guessed it, represents a list that can never be empty.

TODO: Move the Representational Types down here?

## Introducing `IO`

Up until now, we've stated that we like doing things with immutability, representational types, and referential transparency. One thing that sticks out is that we haven’t really covered how to ensure we have all that when it comes to side effects. After all, as you may have guessed, _a side effect is not referentially transparent_. If you print to the screen, that’s a side effect. If the user is unaware that a side effect has occurred, we do not consider it honest.

One way we can make something like printing to a screen referentially transparent is by making it lazy using a function and declaring the result as a type. Let’s do our own so we can see the path we are going. In the following example, we will see that a thunk is a function that returns a value but never accepts an argument. Rather than explicitly expect an empty parenthesis as an argument `()`, we will leave that out. This would be called a _by-name-parameter_ in Scala.

```scala
final case class NotYet(thunk: () => Unit) {
  def run(): Unit =
    thunk()
}
```

> [!NOTE]
> As a note, `Unit` is synonymous with `void` in other languages where we express that there is no return type.

When you create it, nothing runs; you have contained the side effect. 

```scala
val hello: NotYet =
  NotYet(() => println("Hello"))
```

Only when you run it with `run()` does the side effect get evaluated, not before.

```scala
scala> hello.run()
"Hello"
```

Would this be referentially transparent? We can certainly exercise that idea by adding an `andThen` method on `NotYet` and seeing what happens when we compose the two.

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

Combining two NotYet gives us _just an object graph_.

```scala
scala> NotYet(() => println("Hello"))
         .andThen(NotYet(() => println("World")))
val res5: NotYet = NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@478a9195)
```

Can we combine the three? Yes

```scala
scala> NotYet(() => println("Hello"))
         .andThen(NotYet(() => println("World")))
         .andThen(NotYet(() => println("Let's Typelevel!")))
val res6: NotYet = NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@4e9492b6)
```

Let’s stop here and come to an important point. All we are doing with NotYet is suspending a side effect. By putting it in suspense, we can run it by composing it with another function, as we just did. These object graphs are an essential part of how we do things at Typelevel.

We compose data, wire them together, and then wire that to something else.

Another thing to notice is the following `NotYet(rs$line$15$NotYet$$Lambda/0x000001c0016fe690@4e9492b6)` when running in the Scala REPL. This represents an object graph. Everything is data. The more you do this style of programming, the more common you will notice that most of what we do is build objects upon objects until it is time to run.

Time to make a few adjustments; first, I am going to rename `run` to something with a touch of a warning, `runUnsafeSync`. This new term means I wish to run this object graph, **but**, by doing so, we are warning our end user that some side effects may occur. The `sync` indicates that we are doing this on the same thread we are running on.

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

Running the application we created:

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

The problem with `andThen` is that it is good when I want to discard the first part and continue to the second, or a third, like in our `"Hello"`, `"World"`, `"Let's Typelevel"`. We did not need `Hello` to build `World`, and I didn’t need `World` for Let's `Typelevel`. But what if we did? In the following example, let’s throw two dice with `NotYet`.

First, `NotYet` used `Unit`, which returns nothing; let’s parameterize this so we can choose any type. In the following, `[A]` can mean anything - an `Int`, a `String`, a custom `Account`.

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

But we are moving over to dice. Dice are random, or they should be, and chaos needs to be put into a function. It is a side effect.

```scala
val random = scala.util.Random
NotYet(() => Random.nextInt())
```

The issue now, though, is how I take that number and use it in another part of a chain, and on and on and on? Remember, the `println` were just individual calls, and we threw away the result of `Hello` because it returned Unit and really didn’t need to. Now, I need that number, and `andThen` will not cut it. Take your time with it.

IMAGE: An image of a game show or timer?

The answer is `flatMap` and `map`. Remember previously that things are just a composition of the components. Let’s add it!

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
    NotYet(() => f(this.runUnsafeSync()).runUnsafeSync()) 
}
```

I don’t know about you, but between you and me, I think we have the makings of a new Typelevel project. Take a few minutes to really let this one sink in.

Let's roll a die

```scala
import scala.util.Random

val rollDie: NotYet[Int] =
  NotYet(() => Random.between(1, 7))
```

`rollDie` is just an object; nothing is happening. We suspended the _side effect_.

```scala
val rollDie: NotYet[Int] = NotYet(
  rs$line$5$$$Lambda/0x000001fe015ed0e0@3ac3cae8
)
```

We run it by calling `runUnsafeSync`, which means you may end up with a different number, since `runUnsafeSync` is, as the name suggests, unsafe.

```scala
scala> rollDie.runUnsafeSync()
val res1: Int = 3
```

We brought `flatMap` and `map` into all this for a reason: _to compose_. Take a value from one die roll and compose it to another die roll. This is where `flatMap` is always our tool of choice.

```scala
scala> val rollDice: NotYet[(Int, Int)] =
          NotYet(() => Random.between(1, 7))
            .flatMap(firstRoll => NotYet(() => Random.between(1, 7))
            .map(secondRoll => (firstRoll, secondRoll)))

val rollDice: NotYet[(Int, Int)] = NotYet(
  rs$line$3$NotYet$$Lambda/0x000001fe01713358@4705bd7a
)            
```

Here we see a lambda; once again, nothing is running. We are referentially transparent. When we run, everything will execute without safety; each run will have a different number.

```scala
scala> rollDice.runUnsafeSync()
val res7: (Int, Int) = (3, 6)
```

Remember that with a `flatMap`, we can make it a little more elegant using a for-comprehension, given that we are using the many `flatMap`s and one `map` pattern.

```scala
scala> val rollDice: NotYet[(Int, Int)] = 
         for {
             firstRoll <- NotYet(() => Random.between(1,7))
             secondRoll <- NotYet(() => Random.between(1,7))
         } yield (firstRoll, secondRoll)
       
val rollDice: NotYet[(Int, Int)] = NotYet(
  rs$line$3$NotYet$$Lambda/0x000001fe01713358@329fdc4e
)          
```

Rolling the die should still work as before since for-comprehension is used for this purpose.

```scala
scala> rollDice.runUnsafeSync()
val res7: (Int, Int) = (3, 6)
```

Let’s do something electrifying! Let’s keep rolling a pair of dice until we get a lucky number 7. How do we make a loop for this? Let’s try to create a recursive method until we hit the desired base case. One thing to keep in mind is that we want to do this without running anything. We want to set up a lambda.

```scala
def rollUntil(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] = {
    if (???) {

    }
}
```

Therefore, we can’t start with an `if`. If you look at the following example, we cannot hook into any value; we do need a `flatMap` first.

```scala
def rollUntil(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] = {
    notYet.flatMap{ case (firstRoll, secondRoll) => 
       if (firstRoll + secondRoll == 7) 
          NotYet(() => (firstRoll, secondRoll))
       else 
          rollUntil(rollDice)
    }
}
```

Let’s refactor some of this and make it look decent. One thing we notice is `NotYet(() => (firstRoll, secondRoll))`; we can create a method called `pure` and put that into an object. Pure is a special method that we often mean “here is the value. No side effect or suspension required”.

```scala
object NotYet {
   def pure[A](a:A):NotYet[A] = NotYet(() => a)
}
```

```scala
def rollUntil(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] = {
    notYet.flatMap{ case (firstRoll, secondRoll) => 
       if (firstRoll + secondRoll == 7) 
          NotYet.pure((firstRoll, secondRoll))
       else 
          rollUntil(rollDice)
    }
}
```

Next, we can use for-comprehension to break out the first and second rolls and clarify them. As a note, the type to the right of the `<-` arrow has to be the same; in our case, that is NotYet. To clean things up, we can create an aside assignment that doesn’t require the `<-` but is something we want to calculate first before continuing.  We can showcase the aside assignment in a for-comprehension and make it look cleaner.

```scala
def rollUntil(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] =
  for {
    rolls @ (firstRoll, secondRoll) <- notYet
    total = firstRoll + secondRoll
    result <-
      if total == 7 then
        NotYet.pure(rolls)
      else
        rollUntil(rollDice)
  } yield result
```

As a final touch, we can use an inner method to handle the recursion; we can call a single method to do exactly what we need.


```scala
def rollUntil(target: Int): NotYet[(Int, Int)] = {
  def loop(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] =
    for {
      rolls @ (firstRoll, secondRoll) <- notYet
      total = firstRoll + secondRoll
      result <-
        if total == target then
          NotYet.pure(rolls)
        else
          loop(rollDice)
    } yield result

  loop(rollDice)
}
```

### We still don't like it. 

IMAGE: An image of a ventriloquist with a tear, and it's muppet with a tear as well

Booo! Booo! Shame! Shame! There is something wrong. Don’t you feel it? Sure, we have laziness, but it still feels dirty. Having `runUnsafeSync` up in the data definition of `NotYet` is smelly. Can we do better?

#### `sealed` types to the rescue

So far our previous answer had three distinct ideas:

* `pure`, which is a pure computation, no side effects or things we need to suspend
* `delay`, which is something we do need to delay because of perhaps a side effect, and we have to keep it from running
* `flatMap`, which we use for for-comprehensions

Let’s take all three ideas and create true data, with no `runUnsafeSync` mixed into any of this.  Here we will create a `sealed trait`. What is `sealed`? `sealed` is used when you are declaring a contract, such as in a trait` or an `abstract class`, where children must be declared. The difference with sealed is that we, as the designers, are already creating all the possible children; _no one else does_. In the following example, we declare our parent `trait` `sealed`.

```scala
sealed trait NotYet[A]

final case class Pure[A](value: A) extends NotYet[A]

final case class Delay[A](thunk: () => A) extends NotYet[A]

final case class FlatMap[A, B](
    source: NotYet[A],
    continue: A => NotYet[B]
) extends NotYet[B]
```

Instead of using functions, we will use immutable classes to represent what we want to run lazily. `Pure` type for any pure computation, `Delay` used for any side effect computation, `FlatMap`, a type to sequence on `NotYet` into the next. How does this look for our dice? Well, for rolling one die, this becomes the following.

```scala
Delay(() => Random.between(1, 7))
```

For rolling two dice, this becomes this magnificent object graph; note, once again, that nothing is running.

```scala
import scala.util.Random

val rollDice: NotYet[(Int, Int)] =
  FlatMap(
    Delay(() => Random.between(1, 7)),
    firstRoll =>
      FlatMap(
        Delay(() => Random.between(1, 7)),
        secondRoll =>
          Pure((firstRoll, secondRoll))
      )
  )
```

IMAGE: We interrupt this program for a special announcement

Let’s stop for an important point. Many of the libraries that we have in Typelevel do exactly this. We construct object graphs, a lot of object graphs. Once constructed, we will then interpret what we do with that object graph. This is called the **__interpreter pattern__**. Everything up to this point is data. That’s it, and once you see it, then the complexity will fade. It is intimidating at first because the code can look overwhelming, but there is nothing now that should stand in your way.

An analogy that is worth throwing in here is punch cards. In the older days of computing, these were programs. Programmers had to prepare these cards to load them onto a machine – a machine to interpret what those cards wanted.  We are doing the same thing: we are describing what we want our program to do, and we will send it to be interpreted by an interpreter like `runUnsafeSync()`


<div style="text-align: center;">
  <img src="../img/media/welcome/punchcard-blue.png" alt="IBM Punch Card" width="20%" height="20%">
  <img src="../img/media/welcome/punchcard-machine.png" alt="An IBM Punch Card Machine" width="20%" height="20%">
  <p style="font-size: 0.75em; margin-top: 0.5em;">
    Images from <a href="https://en.wikipedia.org/wiki/Punched_card_input/output">Wikipedia: Punched card input/output</a>
  </p>
</div>

Our brains can appreciate the graph for viewing but not for typing it out by hand, so we can use some help here. We will throw in some methods to make life easier, and we can go back to using for comprehensions.

```scala
sealed trait NotYet[A] {
  def flatMap[B](f: A => NotYet[B]): NotYet[B] =
    FlatMap(this, f)

  def map[B](f: A => B): NotYet[B] =
    FlatMap(this, a => Pure(f(a)))
  

}

final case class Pure[A](value: A) extends NotYet[A]

final case class Delay[A](thunk: () => A) extends NotYet[A]

final case class FlatMap[A, B](
    source: NotYet[A],
    continue: A => NotYet[B]
) extends NotYet[B]

object NotYet {
  def pure[A](value: A): NotYet[A] =
    Pure(value)

  def delay[A](value: => A): NotYet[A] =
    Delay(() => value)
    
  def println(str: String): NotYet[Unit] = 
    Delay(() => _root_.scala.Predef.println(str))
}
```

Now that we have some helpers with constructors, `flatMap`, `map`, and a `println`, we can simplify how we do everything. Here is `rollDice`

```scala
import scala.util.Random

val rollDice: NotYet[(Int, Int)] =
  for {
    firstRoll <- NotYet.delay(Random.between(1, 7))
    secondRoll <- NotYet.delay(Random.between(1, 7))
  } yield (firstRoll, secondRoll)
```

Our `rollUntil` can stay the same.

```scala
def rollUntil(target: Int): NotYet[(Int, Int)] = {
  def loop(notYet: NotYet[(Int, Int)]): NotYet[(Int, Int)] =
    for {
      rolls @ (firstRoll, secondRoll) <- notYet
      total = firstRoll + secondRoll
      result <-
        if total == target then
          NotYet.pure(rolls)
        else
          loop(rollDice)
    } yield result

  loop(rollDice)
}
```

This is exciting; now, when you call `rollUntil` you get something deliciously surprising. You get an object graph. That’s it! Congratulations.

```scala
scala> rollUntil(7)
val res1: NotYet[(Int, Int)] = FlatMap(
  source = FlatMap(
    source = Delay(rs$line$3$$$Lambda/0x000001fe011ad800@22a97a1e),
    continue = rs$line$3$$$Lambda/0x000001fe017c0cf0@b8c2c34
  ),
  continue = rs$line$4$$$Lambda/0x000001fe0188ed60@c3a55ce
)
```

We need to run it, or correctly say _interpret it_. Remember the stack of cards analogy? We just described what we wanted; now we interpret it. I am going to rewrite `runUnsafeSync()`, but it is not inside `NotYet`; it is outside. We do not want interpretation inside data.

```scala
object Runner {
  def runUnsafeSync[A](notYet: NotYet[A]): A =
    notYet match {
      case Pure(value) =>
        value

      case Delay(thunk) =>
        thunk()

      case FlatMap(source, continue) =>
        val value = runUnsafeSync(source)
        runUnsafeSync(continue(value))
    }
}
```

Get the popcorn ready. Here we go.

```scala
scala> Runner.runUnsafeSync(rollUntil(7))
val res2: (Int, Int) = (2, 5)
```

C'mon bring it in. We did it. *Hugs* 

That looks amazing. 

We have data separation and interpretation. How about we add some `println`s and make a complete program out of it! A program, which by the way, is also data.

```scala
val program: NotYet[(Int, Int)] =
  for {
    _ <- NotYet.println("About to roll some dice until I get a 7...")
    rolls <- rollUntil(7)
    _ <- NotYet.println(s"Got a 7 with rolls: $rolls")
  } yield rolls
```

And, now, the ultimate refactoring. I am going to rename `NotYet` to `IO`, and while I am at it, I am going to move the `runUnsafeSync` to `IO` and get rid of runner. I just put it on the outside, previously, for demonstration.

```scala
sealed trait IO[A] {
  def flatMap[B](f: A => IO[B]): IO[B] =
    FlatMap(this, f)

  def map[B](f: A => B): IO[B] =
    FlatMap(this, a => Pure(f(a)))
}

final case class Pure[A](value: A) extends IO[A]

final case class Delay[A](thunk: () => A) extends IO[A]

final case class FlatMap[A, B](
    source: IO[A],
    continue: A => IO[B]
) extends IO[B]

object IO {
  def pure[A](value: A): IO[A] =
    Pure(value)

  def delay[A](value: => A): IO[A] =
    Delay(() => value)

  def println(str: String): IO[Unit] =
    Delay(() => _root_.scala.Predef.println(str))

  def runUnsafeSync[A](io: IO[A]): A =
    io match {
      case Pure(value) =>
        value

      case Delay(thunk) =>
        thunk()

      case FlatMap(source, continue) =>
        val value = runUnsafeSync(source)
        runUnsafeSync(continue(value))
    }
}
```

`rollDice` becomes

```scala
import scala.util.Random

val rollDice: IO[(Int, Int)] =
  for {
    firstRoll <- IO.delay(Random.between(1, 7))
    secondRoll <- IO.delay(Random.between(1, 7))
  } yield (firstRoll, secondRoll)
```

`rollUntil` becomes...

```scala
def rollUntil(target: Int): IO[(Int, Int)] = {
  def loop(io: IO[(Int, Int)]): IO[(Int, Int)] =
    for {
      rolls @ (firstRoll, secondRoll) <- io
      total = firstRoll + secondRoll
      result <-
        if total == target then
          IO.pure(rolls)
        else
          loop(rollDice)
    } yield result

  loop(rollDice)
}
```

and our final program becomes...

```scala
val program: IO[(Int, Int)] =
  for {
    _ <- IO.println("About to roll some dice until I get a 7...")
    rolls <- rollUntil(7)
    _ <- IO.println(s"Got a 7 with rolls: $rolls")
  } yield rolls
```

`program` is now represented as an object graph with lambdas; nothing runs at this point.

```scala
val program: IO[(Int, Int)] = FlatMap(
  source = Delay(rs$line$14$IO$$$Lambda/0x000001fe018a4ec8@1ffd4518),
  continue = rs$line$17$$$Lambda/0x000001fe018a51b0@bf7e3a
)
```

Finally, we run it, nay, we _interpret it_.

```scala
val result: (Int, Int) =
         IO.runUnsafeSync(program)
```

```text
About to roll some dice until I get a 7...
Got a 7 with rolls: (3,4)

val result: (Int, Int) = (3, 4)
```

IMAGE: "It's alive!" Show a Frankenstein image with a head of `IO`

Cheers all around! We just reinvented `IO`, a foundational type of Cats-Effect! `IO` represents and helps us handle
items that are not referentially transparent. Cats-Effect is one of our primary libraries built on this principle.

You now know everything. Go forth, and program! But wait! A few more things.

### Understanding Effects

We discussed side effects previously, such as printing to the screen, changing state, and generating random values. A functional effect is a computing behavior represented explicitly in a type. Instead of having only a value of type `A`, we have a value in some context, such as `Option[A]`, `Future[A]`, or `IO[A]`.

Each effect conveys different behavior. An `Option[A]` represents a value that may be absent; a `Future[A]` represents a value that may become available later. An `IO[A]` represents a computation that will produce an `A` when it is run. When you encounter a type with a shape like `F[A]`, it is worth asking what behavior or environment the outer type adds to `A`.

### Programs, Algebras, and Data

There are some other wild terms we use that sound scary but are not, and you should know what they are so you can be more comfortable reading our material.

#### Programs

A program is the composition of smaller functions to create a grander-style application. That’s it. An important facet is that a program is just data. We saw that in our example for our custom `IO[A]`

```scala
val program: IO[(Int, Int)] =
  for {
    _ <- IO.println("About to roll some dice until I get a 7...")
    rolls <- rollUntil(7)
    _ <- IO.println(s"Got a 7 with rolls: $rolls")
  } yield rolls
```

When we see the representation, nothing runs; the program is just data. The final application representation, called a _program_, is ready to be _interpreted_.

```scala
val program: IO[(Int, Int)] = FlatMap(
  source = Delay(rs$line$14$IO$$$Lambda/0x000001fe018a4ec8@1ffd4518),
  continue = rs$line$17$$$Lambda/0x000001fe018a51b0@bf7e3a
)
```
IMAGE: Water pipes, Air ducts, etc.

#### Algebras

Another term we throw around is _algebra_. An algebra describes the contract for how a program should run. For example, a TODO algebra might provide operations for adding, completing, and listing TODO items. The algebra defines the program’s vocabulary while leaving the details of how those operations are performed to an implementation likely using an effect.

```scala
trait Todos {
  def add(description: String): IO[Unit]
  def complete(id: Long): IO[Unit]
  def list: IO[List[Todo]]
}
```

#### Interpreters

An interpreter is how we take all the data and interpret it and run it for a purpose. Consider if we created a `sealed` type language in Scala for SQL. 

```scala
sealed trait SQL

final case class SELECT(
  columns: List[String],
  from: String,
  where: Option[Condition] = None
) extends SQL

final case class INSERT(
  into: String,
  values: List[(String, SQLValue)]
) extends SQL

final case class UPDATE(
  table: String,
  set: List[(String, SQLValue)],
  where: Option[Condition] = None
) extends SQL
```

We would need some definitions for `SQLValue`

```scala
sealed trait SQLValue

object SQLValue {
  final case class Text(value: String) extends SQLValue
  final case class Number(value: Long) extends SQLValue
  final case class Bool(value: Boolean) extends SQLValue
}

```

We would need to define some conditions for our internal SQL language.

```scala
sealed trait Operator

object Operator {
  case object Equal              extends Operator
  case object NotEqual           extends Operator
  case object GreaterThan        extends Operator
  case object GreaterThanOrEqual extends Operator
  case object LessThan           extends Operator
  case object LessThanOrEqual    extends Operator
}
```

And finally a `Condition` that expresses what we are looking for:

```scala
final case class Condition(
  column: String,
  operator: Operator,
  value: SQLValue
)
```

Given our language, we can construct a SQL right in Scala:

```scala
val findIncompleteTodos: SQL =
  SELECT(
    columns = List("id", "description", "completed"),
    from = "todos",
    where = Some(
      Condition(
        column = "completed",
        value = Bool(false)
      )
    )
  )
```

How do we interpret the SQL? We can interpret to only show the results in a pretty printer.

```scala
scala> def interpretPrettyPrint(sql: SQL): String = ???
def interpretPrettyPrint(sql: SQL): String

scala> interpretPostgres(findIncompleteTodos)
res22: SELECT id, description, completed
FROM todos
WHERE completed = false
```

Or we can actually run it against a Database with our frameworks Doobie or Skunk.

```scala
scala> def interpretPostgres(
     |   sql: SQL
     | ): IO[List[(Long, String, Boolean)]] = ???
res24: def interpretPostgres(sql: SQL): IO[List[(Long, String, Boolean)]]

scala> interpretPostgres(findIncompleteTodos)
res25: List(
  (1L, "Learn Cats Effect", false),
  (2L, "Write the introduction", false)
)
```

You can create a whole host of languages that do things and then let the interpreter decide how to run them! Think databases, web frameworks, business processes, testing frameworks, and a lot more.


### The Typelevel Ecosystem

The Typelevel ecosystem consists of several libraries that work together to enable pure functional programming in Scala.

- **Cats**: The basic library providing abstractions for functional programming, including type classes like `Functor`, `Monad`, and `Applicative`, along with useful data types.

- **Cats Effect**: A powerful effect system for managing side effects in a referentially transparent way, centered around the `IO` type that you learned about in this guide.

- **FS2**: A streaming library for building compositional, effectful data pipelines with powerful resource management and backpressure handling.

- **HTTP4s**: A minimal, idiomatic HTTP library built on functional programming principles, perfect for building web services and clients.

- **Circe**: A JSON library that uses type classes and functional programming to provide safe, composable JSON encoding
  and decoding.

- **Doobie**: A principled database access library that brings functional programming to JDBC.

- **Skunk**: A data access library for Postgres built on Cats Effect, providing a purely functional alternative to JDBC.

Many use the same concepts that we covered in this introduction, like creating functions, then composing functions to create larger functions, to create programs, all of which are data. Data again represents just object graphs, and finally, running it through an interpreter. Each library has its own descriptive type and multiple ways to interpret that data.

| Library     | Main descriptive type                  | What it describes                                       | Common way to interpret or run it                    |
|-------------|----------------------------------------|---------------------------------------------------------|------------------------------------------------------|
| Cats Effect | `IO[A]`                                | A computation that produces an `A`                      | `IOApp`; `unsafeRunSync()` for REPL experiments      |
| FS2         | `Stream[F, A]`                         | An effectful stream of `A` values                       | `compile.toList`, `compile.drain`, or `compile.last` |
| http4s      | `HttpRoutes[F]` or `HttpApp[F]`        | How HTTP requests should be handled                     | A server backend such as `EmberServerBuilder`        |
| Circe       | `Json`, `Encoder[A]`, and `Decoder[A]` | JSON data and conversions between JSON and Scala values | `asJson`, `json.as[A]`, or `decode[A](text)`         |

While the list above shows some of our core libraries and frameworks, we have many more. Take a look at our [projects page](https://typelevel.org/projects/) and see if something interests you further.

### Conclusion

Typelevel’s products may seem large and foreboding, including some of our terminology. The ideas underneath them all begin small; we compose these functions into larger programs, and along the way the compiler helps us stay in check.

We learned why concepts like purity and referential transparency matter to us. Code is easier to understand when an expression doesn’t produce hidden surprises. Real-life applications still need features like randomness, databases, file reads and writes, ID generation, and state changes. We recognize that they are needed, but we can program them responsibly.  So we describe all these using an effect as we described in this introduction.

All these patterns are employed in the Typelevel ecosystem. Cats provide useful data types and tools for composition. Cats Effect gives us IO. FS2 describes streams, http4s describes HTTP applications, Circe describes JSON conversions, and Doobie and Skunk describe database work. Each library applies the same broad idea to a different problem: describe small pieces, compose them into a program, and interpret that program at the proper boundary.

You do not need to know every abstraction before getting started. Begin with the types in front of you. Ask what they represent, what guarantees they provide, and what the surrounding context adds to the value inside. Then use `map`, `flatMap`, and `for-comprehensions` to assemble those small pieces into something larger.

Typelevel is not only a collection of libraries. It is a community of people learning, teaching, and building together. Wherever you are on your functional programming journey, you are welcome to ask questions, explore the projects that interest you, and contribute when you are ready. Start small, compose what you have, and build from there.
