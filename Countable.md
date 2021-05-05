# Countable

This file defines and provides default implementation for `Countable`, and conforms `BinaryInteger` types in the standard library to it.
A type representing members of a countable set.

``` swift
public protocol Countable: Strideable where Stride: BinaryInteger 
```

By definition, a set 𝑆 is countable if and only if each member of 𝑆 can be mapped to a distinct natural number without running out of all natural numbers, i.e. symbolically, iff ∀𝑠 ∈ 𝑆, ∃𝑛 ∈ ℕ, 𝑓(𝑛) = 𝑠. If a type can be considered as a set of all its possible instance values, then `T` is countable if and only if there exists a function `f` that takes a natural number`n` as its only argument, where the set of all possible `f(n)` equals to the set of all possible values of `T`. In pseudocode,

``` swift
///	Maps a value `x` of type `X` to a value `y` of type `Y`.
func f<X, Y>(x: X) -> Y { /* ... */ }

///	Generates a set of all possible values of type `S`.
func allPossibleValues<S>(_ type: S.type) -> Set<S> { /* ... */ }

///	The set of all possible values of type `T`.
let allPossibleValuesOfT: Set<T> = allPossibleValues(of: T.self)

///	The set of all natural numbers.
let allNaturalNumbers: Set<ℕ> = allPossibleValues(of: ℕ.self)

///	The set of all possible values of `T` mapped From natural numbers.
let valuesOfTMappedFromNaturalNumbers: Set<T> = Set(
	allNaturalNumbers.map { n in f(n) }
)

if allPossibleValuesOfT = valuesOfTMappedToNaturalNumbers {
	//	T is countable.
} else {
	//	T is uncountable.
}
```

In the pseudocode above, there is no possible implementation for function `allPossibleValues` that can generate `allNaturalNumbers`. This is because the `count` of every `Set` instance is restricted by the finite size of `Set.Index`, that of `Int`, and that of physical memory available. The same size restriction exists for all Swift types, not just `Set.Index` and `Int`, which in practice renders all types as sets of binary sequences of fixed-lengths. Because all such sets are countable, one might be inclined to consider all Swift types countable. However, in general use cases, physically restrictions are often ignored, and types are treated as perfect representations of the mathematical concepts they intend to model. For example, although `Double` is constrained to a fixed size of 64 bits, with all its instances having finite precisions and together forming a subset of rational numbers, it intends to model the entire set of real numbers, as indicated by its static properties such as `Double.pi` and `Double.infinity`. Because the set of all real numbers is uncountable, `Double` is uncountable.

Most Swift types such as `String` and `[Int]` can be proven uncountable by either a surjective mapping to `Double`, or by Cantor's diagonal argument. A simplified general rule of thumb to finding a type `T`'s countability, without going through a rigorous mathematical proof, is answering this question: "If given an arbitrary instance of the type `T`, can one reasonably deduce the next in line with a stable algorithm?" If the answer is yes, then the type is countable, otherwise uncountable.

Currently, as of Swift 5.3, among types defined in the standard library, only `BinaryInteger`-conforming types, `Void`, and `Never` are countable by the rules listed above. However, only `BinaryInteger`-conforming types conform to `Countable`. `Void` can not conform to `Countable` because tuples can not be extended. `Never` can not conform to `Countable` because the type is uninhabited, i.e. ∅.

# Conforming to the Countable Protocol

If you If you create a custom type that conceptually models a countable set, make sure that it conforms to the `Countable` protocol in order to give a more useful and more efficient interface for operations such as calculating proximity between values. To add `Countable` conformance to your type, you must declare at least the `instance(immediatelyPreceding)` and `instance(immediatelySucceeding)` static functions. In addition, you must ensure that for all the type's instances, both `self.borders(on: self.immediatePredecessor)` and `self.borders(on: self.immediateSuccessor)` must evaluate to `true`.

> 

> 

> 

## Inheritance

`Strideable`

## Default Implementations

### `immediatePredecessor`

The value that immediately precedes the current value.

``` swift
@inlinable
	public var immediatePredecessor: Self 
```

The value is the one that immediately precedes the current value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the greatest value less than `self`, but it doesn't have to be.

### `immediateSuccessor`

The value that immediately succeeds the current value.

``` swift
@inlinable
	public var immediateSuccessor: Self 
```

The value is the one that immediately succeeds the current value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the least value greater than `self`, but it doesn't have to be.

### `immediatelyPrecedes(_:)`

Inspects if this value immediately precedes the given other value.

``` swift
@inlinable
	public func immediatelyPrecedes(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other value.

### `immediatelySucceeds(_:)`

Inspects if this value immediately succeeds the given other value.

``` swift
@inlinable
	public func immediatelySucceeds(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other value.

### `borders(on:)`

Inspects if this value is right next to the given other value.

``` swift
@inlinable
	public func borders(on other: Self) -> Bool 
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are right next to each other, `false` otherwise.

### `sharesCommonNeighbor(with:)`

Inspects if this value shares a common neighbor with the given other value.

``` swift
@inlinable
	public func sharesCommonNeighbor(with other: Self) -> Bool 
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are both right next to a 3rd value, `false` otherwise.

### `separates(from:byDegrees:)`

Inspects the correctness of the Bacon number (or, degrees of separation) between this value and the given other value.

``` swift
@inlinable
	public func separates(from other: Self, byDegrees degrees: Stride) -> Bool 
```

If `Self` conforms to `BinaryInteger`, then in most cases, `self.separates(from: other, byDegrees: degrees)` is equivalent to `Stride(max(self, other) - min(self, other)) == degrees`. However, the equivalence breaks when `Self.min.distance(to: Self.max)` is greater than `Stride.max`, i.e. when the maximal distance between `self` and `other` is too large for `Stride` to represent.

> 

> 

> 

> 

#### Parameters

  - other: The given other value.
  - degrees: The Bacon number.

#### Returns

`true` if the Bacon number is correct, `false` otherwise.

### `instance(immediatelyPreceding:)`

Returns the value less than the given value by 1.

``` swift
@inlinable
	public static func instance(immediatelyPreceding value: Self) -> Self 
```

> 

> 

#### Parameters

  - value: The given other value.

#### Returns

`value - 1`.

### `instance(immediatelySucceeding:)`

Returns the value greater than the given value by 1.

``` swift
@inlinable
	public static func instance(immediatelySucceeding value: Self) -> Self 
```

> 

> 

#### Parameters

  - value: The given other value.

#### Returns

`value + 1`.

### `instance(immediatelyPreceding:)`

Returns the value less than the given value by 1.

``` swift
@inlinable
	public static func instance(immediatelyPreceding value: Self) -> Self 
```

> 

#### Parameters

  - value: The given other value.

#### Returns

`value - 1`.

### `instance(immediatelySucceeding:)`

Returns the value greater than the given value by 1.

``` swift
@inlinable
	public static func instance(immediatelySucceeding value: Self) -> Self 
```

> 

#### Parameters

  - value: The given other value.

#### Returns

`value + 1`.

### `separates(from:byDegrees:)`

Inspects the correctness of the Bacon number (or, degrees of separation) between this integer and the given other integer.

``` swift
@inlinable
	public func separates(from other: Self, byDegrees degrees: Stride) -> Bool 
```

> 

> 

#### Parameters

  - other: The given other value.
  - degrees: The Bacon number.

#### Returns

`true` if the Bacon number is correct, `false` otherwise.

### `separates(from:byDegrees:)`

Inspects the correctness of the Bacon number (or, degrees of separation) between this unsigned integer and the given other unsigned integer.

``` swift
@inlinable
	public func separates(from other: Self, byDegrees degrees: Stride) -> Bool 
```

> 

> 

#### Parameters

  - other: The given other value.
  - degrees: The Bacon number.

#### Returns

`true` if the Bacon number is correct, `false` otherwise.

## Requirements

### instance(immediatelyPreceding:​)

Returns the value that immediately precedes the given value.

``` swift
@inlinable
	static func instance(immediatelyPreceding value: Self) -> Self
```

#### Parameters

  - value: The given value.

#### Returns

The value that immediately precedes the given value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the greatest value less than `self`, but it doesn't have to be.

### instance(immediatelySucceeding:​)

Returns the value that immediately succeeds the given value.

``` swift
@inlinable
	static func instance(immediatelySucceeding value: Self) -> Self
```

#### Parameters

  - value: The given value.

#### Returns

The value that immediately succeeds the given value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the least value greater than `self`, but it doesn't have to be.

### immediatePredecessor

The value that immediately precedes the current value.

``` swift
@inlinable
	var immediatePredecessor: Self 
```

The value is the one that immediately precedes the current value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the greatest value less than `self`, but it doesn't have to be.

### immediateSuccessor

The value that immediately succeeds the current value.

``` swift
@inlinable
	var immediateSuccessor: Self 
```

The value is the one that immediately succeeds the current value, with all possible values of type `Self` ordered ascending by their mapped natural numbers. It can be the least value greater than `self`, but it doesn't have to be.

### immediatelyPrecedes(\_:​)

Inspects if this value immediately precedes the given other value.

``` swift
@inlinable
	func immediatelyPrecedes(_ other: Self) -> Bool
```

#### Parameters

  - other: The other value.

### immediatelySucceeds(\_:​)

Inspects if this value immediately succeeds the given other value.

``` swift
@inlinable
	func immediatelySucceeds(_ other: Self) -> Bool
```

#### Parameters

  - other: The other value.

### borders(on:​)

Inspects if this value is right next to the given other value.

``` swift
@inlinable
	func borders(on other: Self) -> Bool
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are right next to each other, `false` otherwise.

### sharesCommonNeighbor(with:​)

Inspects if this value shares a common neighbor with the given other value.

``` swift
@inlinable
	func sharesCommonNeighbor(with other: Self) -> Bool
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are both right next to a 3rd value, `false` otherwise.

### separates(from:​byDegrees:​)

Inspects the correctness of the Bacon number (or, degrees of separation) between this value and the given other value.

``` swift
@inlinable
	func separates(from other: Self, byDegrees degrees: Stride) -> Bool
```

#### Parameters

  - other: The given other value.
  - degrees: The Bacon number.

#### Returns

`true` if the Bacon number is correct, `false` otherwise.
