# Interval

This file contains the definition of the `Interval` generic struct, along with its extensions. Extensions of `IntervalMember` that closely relate to `Interval` are also contained within, but potentially will be moved into their own files.
An interval.

``` swift
public struct Interval<Member: IntervalMember> 
```

An interval has a lower boundary and an upper boundary, and a lower endpoint and an upper endpoint. It represents a range, or a continuous set, of values of a `IntervalMember` type. Each boundary can be either closed or open (or, inclusive or exclusive), and each endpoint can be either bounded or unbounded. A closed boundary includes its corresponding endpoint in the interval, while an open boundary does not. A bounded endpoint provides a tangible boundary for the interval; an unbounded lower endpoint is equivalent to the abstract negative infinity, an unbounded upper endpoint the positive infinity. An unbounded endpoint always comes with an open boundary.

## Cardinality

Defined by its boundaries and endpoints, an interval can be empty, degenerate, or proper: An empty interval contains no members, a degenerate interval 1 and only 1 member, and a proper interval more than 1 member.

## Iterating Direction

An interval whose `Member` conforms to the `Strideable` protocol is iterated in the inverse (descending) order, if `isInverse` is set to `true`. If `Member` doesn't conform to `Strideable`, then `isInverse` is accessible, but has no effects.

## Equality Comparison

When two intervals are compared for equality, only their boundaries and endpoints are considered; their iterating directions are ignored:

``` swift
let interval1 = Interval(from: 0, to: 1, .inclusive, inInverseStridingDirection: false)
let interval2 = Interval(from: 0, to: 1, .inclusive, inInverseStridingDirection: true)
print(interval1 == interval2)	//	true
```

All empty intervals with the same `Member` type are equal; no empty interval is equal to any non-empty interval:

``` swift
let interval3 = Interval(from: 0, to: 0, .exclusive)
let interval4 = Interval(from: 3, to: 2, .exclusive)
let interval5 = Interval(from: 0, to: 0, .inclusive)
print(interval3 == interval4)	//	true
print(interval3 == interval5)	//	false
```

> 

> 

## Inheritance

`CustomStringConvertible`, `Equatable`, `LosslessStringConvertible`

## Initializers

### `init(lowerBoundary:lowerEndpoint:upperEndpoint:upperBoundary:inInverseStridingDirection:)`

Creates an interval with the given boundaries and endpoints.

``` swift
public init(
		lowerBoundary lowerBoundaryAccessibility: IntervalBoundaryAccessibility,
		lowerEndpoint: Endpoint,
		upperEndpoint: Endpoint,
		upperBoundary upperBoundaryAccessibility: IntervalBoundaryAccessibility,
		inInverseStridingDirection isInverse: Bool = false
	) 
```

#### Parameters

  - lowerBoundaryAccessibility: The interval's lower boundary accessibility.
  - lowerEndpoint: The interval's lower endpoint.
  - upperEndpoint: The interval's upper endpoint.
  - upperBoundaryAccessibility: The interval's upper boundary accessibility.
  - isInverse: Whether the interval is iterated in the inverse (descending) direction, if `Member` conforms to `Strideable`, default `false`.

### `init(from:_:to:_:inInverseStridingDirection:)`

Creates an interval with the given boundaries and endpoints.

``` swift
@inlinable
	public init(
		from lowerEndpoint: Member, _ lowerBoundaryAvailability: IntervalBoundaryAvailability,
		to upperEndpoint: Member, _ upperBoundaryAvailability: IntervalBoundaryAvailability,
		inInverseStridingDirection isInverse: Bool = false
	) 
```

#### Parameters

  - lowerEndpoint: The interval's lower endpoint.
  - lowerBoundaryAvailability: Whether the interval's lower boundary includes or excludes its corresponding endpoint.
  - upperEndpoint: The interval's upper endpoint.
  - upperBoundaryAvailability: Whether the interval's upper boundary includes or excludes its corresponding endpoint.
  - isInverse: Whether the interval is iterated in the inverse (descending) direction, if `Member` conforms to `Strideable`, default `false`.

### `init(from:to:_:inInverseStridingDirection:)`

Creates an interval with the given endpoints and overall boundary availability.

``` swift
@inlinable
	public init(
		from lowerEndpoint: Member, to upperEndpoint: Member, _ boundariesAvailability: IntervalBoundaryAvailability,
		inInverseStridingDirection isInverse: Bool = false
	) 
```

#### Parameters

  - lowerEndpoint: The interval's lower endpoint.
  - upperEndpoint: The interval's upper endpoint.
  - boundariesAvailability: Whether the interval's boundaries include or exclude both endpoints.
  - isInverse: Whether the interval is iterated in the inverse (descending) direction, if `Member` conforms to `Strideable`, default `false`.

### `init(toUnboundedFrom:_:inInverseStridingDirection:)`

Creates an upper-unbounded interval with the given lower boundary availability and endpoint.

``` swift
@inlinable
	public init(
		toUnboundedFrom lowerEndpoint: Member, _ lowerBoundaryAvailability: IntervalBoundaryAvailability,
		inInverseStridingDirection isInverse: Bool = false
	) 
```

#### Parameters

  - lowerEndpoint: The interval's lower endpoint.
  - lowerBoundaryAvailability: Whether the interval's lower boundary includes or excludes its corresponding endpoint.
  - isInverse: Whether the interval is iterated in the inverse (descending) direction, if `Member` conforms to `Strideable`, default `false`.

### `init(fromUnboundedTo:_:inInverseStridingDirection:)`

Creates a lower-unbounded interval with the given upper boundary availability and endpoint.

``` swift
@inlinable
	public init(
		fromUnboundedTo upperEndpoint: Member, _ upperBoundaryAvailability: IntervalBoundaryAvailability,
		inInverseStridingDirection isInverse: Bool = false
	) 
```

#### Parameters

  - upperEndpoint: The interval's upper endpoint.
  - upperBoundaryAvailability: Whether the interval's upper boundary includes or excludes its corresponding endpoint.
  - isInverse: Whether the interval is iterated in the inverse (descending) direction, if `Member` conforms to `Strideable`, default `false`.

### `init(closedRange:)`

Creates an interval from the given closed range.

``` swift
@inlinable
	public init(closedRange: ClosedRange<Member>) 
```

#### Parameters

  - closedRange: The closed range.

### `init(range:)`

Creates an interval from the given lower-closed bounded range.

``` swift
@inlinable
	public init(range: Range<Member>) 
```

#### Parameters

  - range: The lower-closed bounded range.

### `init(lowerBoundedPartialRange:)`

Creates an interval from the given lower-bounded partial range.

``` swift
@inlinable
	public init(lowerBoundedPartialRange: PartialRangeFrom<Member>) 
```

#### Parameters

  - lowerBoundedPartialRange: The lower-bounded partial range.

### `init(upperBoundedAndClosedPartialRange:)`

Creates an interval from the given upper-bounded and -closed partial range.

``` swift
@inlinable
	public init(upperBoundedAndClosedPartialRange: PartialRangeThrough<Member>) 
```

#### Parameters

  - upperBoundedAndClosedPartialRange: The upper-bounded and -closed partial range.

### `init(upperBoundedAndOpenPartialRange:)`

Creates an interval from the given upper-bounded and -open partial range.

``` swift
@inlinable
	public init(upperBoundedAndOpenPartialRange: PartialRangeUpTo<Member>) 
```

#### Parameters

  - upperBoundedAndOpenPartialRange: The upper-bounded and -open partial range.

### `init(unboundedRange:)`

Creates an interval from the given unbounded range.

``` swift
@inlinable
	public init(unboundedRange: UnboundedRange) 
```

#### Parameters

  - unboundedRange: The unbounded range.

## Properties

### `lowerBoundaryAccessibility`

The interval's lower boundary accessibility.

``` swift
public let lowerBoundaryAccessibility: IntervalBoundaryAccessibility
```

### `upperBoundaryAccessibility`

The interval's upper boundary accessibility.

``` swift
public let upperBoundaryAccessibility: IntervalBoundaryAccessibility
```

### `lowerBoundaryAvailability`

The interval's lower boundary availability.

``` swift
public var lowerBoundaryAvailability: IntervalBoundaryAvailability 
```

### `upperBoundaryAvailability`

The interval's upper boundary availability.

``` swift
public var upperBoundaryAvailability: IntervalBoundaryAvailability 
```

### `lowerEndpoint`

The interval's lower endpoint.

``` swift
public let lowerEndpoint: Endpoint
```

### `upperEndpoint`

The interval's upper endpoint.

``` swift
public let upperEndpoint: Endpoint
```

### `unbounded`

An unbounded interval.

``` swift
@inlinable
	public static var unbounded: Self 
```

### `isClosed`

A Boolean value indicating whether the interval is closed.

``` swift
@inlinable
	public var isClosed: Bool 
```

### `isOpen`

A Boolean value indicating whether the interval is open.

``` swift
@inlinable
	public var isOpen: Bool 
```

### `isHalfOpen`

A Boolean value indicating whether the interval is half-open.

``` swift
@inlinable
	public var isHalfOpen: Bool 
```

### `isLowerClosed`

A Boolean value indicating whether the interval's lower boundary is closed.

``` swift
public let isLowerClosed: Bool
```

### `isUpperClosed`

A Boolean value indicating whether the interval's upper boundary is closed.

``` swift
public let isUpperClosed: Bool
```

### `isLowerOpen`

A Boolean value indicating whether the interval's lower boundary is open.

``` swift
@inlinable
	public var isLowerOpen: Bool 
```

### `isUpperOpen`

A Boolean value indicating whether the interval's upper boundary is open.

``` swift
@inlinable
	public var isUpperOpen: Bool 
```

### `isBounded`

A Boolean value indicating whether the interval is bounded.

``` swift
@inlinable
	public var isBounded: Bool 
```

### `isUnbounded`

A Boolean value indicating whether the interval is unbounded.

``` swift
@inlinable
	public var isUnbounded: Bool 
```

### `isHalfBounded`

A Boolean value indicating whether the interval is half-bounded.

``` swift
@inlinable
	public var isHalfBounded: Bool 
```

### `isLowerBounded`

A Boolean value indicating whether the interval's lower endpoint is bounded.

``` swift
public let isLowerBounded: Bool
```

### `isUpperBounded`

A Boolean value indicating whether the interval's upper endpoint is bounded.

``` swift
public let isUpperBounded: Bool
```

### `isLowerUnbounded`

A Boolean value indicating whether the interval's lower endpoint is unbounded.

``` swift
@inlinable
	public var isLowerUnbounded: Bool 
```

### `isUpperUnbounded`

A Boolean value indicating whether the interval's upper endpoint is unbounded.

``` swift
@inlinable
	public var isUpperUnbounded: Bool 
```

### `interior`

The interval's interior.

``` swift
@inlinable
	public var interior: Self 
```

The interior of an interval *I* is the largest open interval that is contained in *I*; it is also the set of points in *I* which are not endpoints of *I*.

An empty interval's interior is an empty interior.

### `closure`

The interval's closure.

``` swift
@inlinable
	public var closure: Self 
```

The closure of an interval *I* is the smallest closed interval that contains *I*; it is also the set *I* augmented with its finite endpoints.

### `isInverse`

A Boolean value indicating whether the interval is iterated in the inverse (descending) direction.

``` swift
public private(set) var isInverse: Bool = false
```

It's only effective if `Member` conforms to `Strideable`.

### `isEmpty`

A Boolean value indicating whether the interval contains no members.

``` swift
@inlinable
	public var isEmpty: Bool 
```

### `isDegenerate`

A Boolean value indicating whether the interval contains 1 and only 1 member.

``` swift
@inlinable
	public var isDegenerate: Bool 
```

### `isProper`

A Boolean value indicating whether the interval contains more than 1 member.

``` swift
@inlinable
	public var isProper: Bool 
```

### `degenerateMember`

The only member in a degenerate interval.

``` swift
@inlinable
	public var degenerateMember: Member? 
```

If the interval isn't degenerate, the value of this property is `nil`

### `first`

The first member of an interval.

``` swift
@inlinable
	public var first: Member? 
```

If the interval is empty, if it is lower-unbounded, or if it is lower-open and proper and its members uncountable, then the first member of the interval is considered unreachable, and the value of this property is `nil`.

If the interval is degenerate, then `first == last`, and neither is `nil`.

### `last`

The last member of an interval.

``` swift
@inlinable
	public var last: Member? 
```

If the interval is empty, if it is upper-unbounded, or if it is upper-open and proper and its members uncountable, then the last member of the interval is considered unreachable, and the value of this property is `nil`.

If the interval is degenerate, then `last == first`, and neither is `nil`.

## Methods

### `reverse()`

Reverses the interval's iterating direction.

``` swift
public mutating func reverse() 
```

It's only effective if `Member` conforms to `Strideable`.

### `reversed()`

Creates a copy of the interval with its iterating direction reversed.

``` swift
@inlinable
	public func reversed() -> Self 
```

It's only effective if `Member` conforms to `Strideable`.

#### Returns

A copy of the interval with its iterating direction reversed.

### `contains(_:)`

Returns a Boolean value indicating whether the given value is contained within the interval.

``` swift
@inlinable
	public func contains(_ value: Member) -> Bool 
```

#### Parameters

  - value: The value to check for containment.

#### Returns

`true` if `value` is contained within the interval; otherwise, `false`.

### `isSubinterval(of:)`

Returns a Boolean value that indicates whether this interval is a subinterval of the given other interval.

``` swift
public func isSubinterval(of other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval is a subinterval of `other`; otherwise, `false`.

### `isStrictSubinterval(of:)`

Returns a Boolean value that indicates whether this interval is a strict subinterval of the given other interval.

``` swift
@inlinable
	public func isStrictSubinterval(of other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval is a strict subinterval of `other`; otherwise, `false`.

### `isSuperinterval(of:)`

Returns a Boolean value that indicates whether this interval is a super-interval of the given other interval.

``` swift
@inlinable
	public func isSuperinterval(of other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval is a super-interval of `other`; otherwise, `false`.

### `isStrictSuperinterval(of:)`

Returns a Boolean value that indicates whether this interval is a strict super-interval of the given other interval.

``` swift
@inlinable
	public func isStrictSuperinterval(of other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval is a strict super-interval of `other`; otherwise, `false`.

### `overlaps(_:)`

Returns a Boolean value that indicates whether this interval overlaps the given other interval.

``` swift
@inlinable
	public func overlaps(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval overlaps `other`; otherwise, `false`.

### `fullyPrecedes(_:)`

Returns a Boolean value that indicates whether this interval fully precedes the given other interval.

``` swift
@inlinable
	public func fullyPrecedes(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval fully precedes `other`, and neither is empty; otherwise, `false`.

### `fullySucceeds(_:)`

Returns a Boolean value that indicates whether this interval fully succeeds the given other interval.

``` swift
@inlinable
	public func fullySucceeds(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval fully succeeds `other`, and neither is empty; otherwise, `false`.

### `immediatelyPrecedes(_:)`

Returns a Boolean value that indicates whether this interval fully precedes and adjoins the given other interval.

``` swift
@inlinable
	public func immediatelyPrecedes(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval immediately precedes `other`, and neither is empty; otherwise, `false`.

### `immediatelySucceeds(_:)`

Returns a Boolean value that indicates whether this interval fully succeeds and adjoins the given other interval.

``` swift
@inlinable
	public func immediatelySucceeds(_ other: Self) -> Bool 
```

#### Parameters

  - other: The other interval.

#### Returns

`true` if the interval immediately succeeds `other`, and neither is empty; otherwise, `false`.

### `intersection(_:)`

Returns the largest subinterval shared by this interval and the given other interval.

``` swift
public func intersection(_ other: Self) -> Self 
```

> 

#### Parameters

  - other: The given other interval.

#### Returns

The empty one, if either `self` or `other` is empty; otherwise, a new interval formed with the greater of `self` and `other`'s lower bounds and the lesser of their upper bounds. The new interval's iterating direction stays the same as `self`'s.

### `formIntersection(_:)`

Removes the members of this interval that aren’t also in the given other interval.

``` swift
@inlinable
	public mutating func formIntersection(_ other: Self) 
```

#### Parameters

  - other: the given other interval.

### `relative(to:)`

Returns the interval of indices described by another interval within the given collection.

``` swift
@inlinable
	public func relative<C: Collection>(to collection: C) -> Interval<Member> where C.Index == Member 
```

You can use the `relative(to:)` method to convert an interval, which could be half- or fully unbounded, into a bounded interval. The *new* bounded lower endpoint will have a closed boundary, and upper endpoint open. The following example uses this method to convert `(-∞, 4)` into `[0, 4)`, using an array instance to bound the interval with a lower endpoint.

``` swift
let numbers = [10, 20, 30, 40, 50, 60, 70]
let upToFour = ∙∙<4

let i1 = upToFour.relative(to: numbers)
//	i1 == 0≤∙<4
```

The `i1` interval is bounded on the lower end by `0` because that is the starting index of the `numbers` array. When the collection passed to
`relative(to:)` starts with a different index, that index is used as the lower endpoint instead. The next example creates a slice of `numbers` starting at index `2`, and then uses the slice with `relative(to:)` to convert `upToFour` to a bounded interval.

``` swift
let numbersSuffix = numbers[2≤∙∙]
//	numbersSuffix == [30, 40, 50, 60, 70]

let i2 = upToFour.relative(to: numbersSuffix)
//	i2 == 2≤∙<4
```

Use this method only if you need the bounded interval it produces. To access a slice of a collection using an interval, use the collection's generic subscript that uses an interval as its parameter.

``` swift
let numbersPrefix = numbers[upToFour]
//	numbersPrefix == [10, 20, 30, 40]
```

#### Parameters

  - collection: The collection to evaluate this interval in relation to.

#### Returns

An interval suitable for slicing `collection`. The returned interval is *not* guaranteed to be inside the bounds of `collection`. Callers should apply the same preconditions to the return value as they would to an interval provided directly by the user.

## Operators

### `∈`

``` swift
@inlinable
	public static func ∈ (_ possibleMember: Member, _ interval: Self) -> Bool 
```

### `∉`

``` swift
@inlinable
	public static func ∉ (_ possibleMember: Member, _ interval: Self) -> Bool 
```

### `∋`

``` swift
@inlinable
	public static func ∋ (_ interval: Self, _ possibleMember: Member) -> Bool 
```

### `∌`

``` swift
@inlinable
	public static func ∌ (_ interval: Self, _ possibleMember: Member) -> Bool 
```

### `~=`

Returns a Boolean value indicating whether a value is included in an interval.

``` swift
@inlinable
	public static func ~= (pattern: Self, value: Member) -> Bool 
```

You can use the pattern-matching operator (`~=`) to test whether a value is included in an interval. The pattern-matching operator is used internally in `case` statements for pattern matching. The following example uses the `~=` operator to test whether an integer is included in an interval of single-digit numbers:

``` swift
let chosenNumber = 3
if 0<∙≤10 ~= chosenNumber {
    print("\(chosenNumber) is a single digit.")
}
//	Prints "3 is a single digit."
```

#### Parameters

  - pattern: An interval
  - bound: A value to match against `pattern`.

#### Returns

`true` if `value` is contained within `pattern`; otherwise, `false`.

### `∩`

Returns the largest subinterval shared by this interval and the given other interval.

``` swift
@inlinable
	public static func ∩ (lhs: Self, rhs: Self) -> Self 
```

> 

#### Parameters

  - lhs: An interval.
  - rhs: Another interval.

#### Returns

The empty one, if either `lhs` or `rhs` is empty; otherwise, a new interval formed with the greater of `lhs` and `rhs`'s lower bounds and the lesser of their upper bounds. The new interval's iterating direction stays the same as `lhs`'s.

### `==`

``` swift
@inlinable
	public static func == (lhs: Self, rhs: Self) -> Bool 
```
