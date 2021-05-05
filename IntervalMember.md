# IntervalMember

A type that can be accepted by `Interval` as its `Member`.

``` swift
public protocol IntervalMember: Comparable 
```

In order to find its cardinality, an interval needs to compare the proximity of its lower and upper endpoints. The proximity comes in the form of degrees of separation between the 2 endpoints' values.

`isEmpty`, `isDegenerate`, and `isProper` are `Interval`'s 3 computed instance properties for inspecting an interval's cardinality. They compare the proximity of the lower and upper endpoints through the instance method `borders(on:)`, which returns `true` if and only if `Member` is `Countable` and the endpoints are right next to each other (1 degree of separation). When the interval is bounded with its endpoints having different values, the degrees of separation between the endpoints is computable only if their type represent only members of a countable set, i.e. if the type is `Countable` such as `Int`.

The definition of `Interval` dictates that `Interval.Member` must be `Comparable`. An earlier implementation of the `Interval` module extends `Comparable` with `borders(on:)` to achieve proximity comparison between endpoints, and differentiate the method's behaviour for countable types from that for uncountable types through protocol specialisation. This approach turned out to be insufficient, because members defined in protocol extensions receive static dispatch, which always treats `Interval.Member` as an uncountable type. The only way around this restriction is using a protocol requirement, namely `IntervalMember`.

`IntervalMember` does not provide default Implementation to methods it requires. Instead, they are provided by `Countable` (for countable types) and as an extension to `Comparable` (for uncountable types). This is for several reasons:

1.  `IntervalMember` is itself a workaround around static dispatch of `Comparable`'s methods. Since `Comparable` is still the principle identity of `IntervalMember` types, the implementation should be in a `Comparable` extension.

2.  Conceptually, the methods required by `IntervalMember` should be available to all `Comparable` types, without them explicitly conforming to `IntervalMember` first.

3.  Because `Countable` inherits from `Comparable` (via `Strideable`), not from `IntervalMember`, it's structurally more balanced to have the methods implemented in `Countable` and `Comparable`.

# Conforming to the IntervalMember Protocol

Conformance to `IntervalMember` are already added to all `Comparable` types in the standard library and Foundation. New types need only conformance to `Comparable` first, before conforming to `IntervalMember`.

> 

> 

## Inheritance

`Comparable`

## Default Implementations

### `≤∙≤`

Creates a closed and bounded interval from the given endpoints.

``` swift
@_transparent
	public static func ≤∙≤ (lowerEndpoint: Self, upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.
  - upperEndpoint: The given upper endpoint.

#### Returns

A closed and bounded interval.

### `≤∙<`

Creates a lower-closed, upper-open, and bounded interval from the given endpoints.

``` swift
@_transparent
	public static func ≤∙< (lowerEndpoint: Self, upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.
  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-closed, upper-open, and bounded interval.

### `<∙≤`

Creates a lower-open, upper-closed, and bounded interval from the given endpoints.

``` swift
@_transparent
	public static func <∙≤ (lowerEndpoint: Self, upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.
  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-open, upper-closed, and bounded interval.

### `<∙<`

Creates an open and bounded interval from the given endpoints.

``` swift
@_transparent
	public static func <∙< (lowerEndpoint: Self, upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.
  - upperEndpoint: The given upper endpoint.

#### Returns

An open and bounded interval.

### `∙∙≤`

Creates a lower-open and -unbounded and upper-closed and -bounded interval from the given upper endpoint.

``` swift
@_transparent
	public static prefix func ∙∙≤ (upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-open and -unbounded and right-closed and -bounded interval.

### `∙∙<`

Creates a lower-unbounded, upper-bounded, and open interval from the given upper endpoint.

``` swift
@_transparent
	public static prefix func ∙∙< (upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-unbounded, upper-bounded, and open interval.

### `≤∙∙`

Creates a lower-closed and -bounded and upper-open and -unbounded interval from the given lower endpoint.

``` swift
@_transparent
	public static postfix func ≤∙∙ (lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-closed and -bounded and upper-open and -unbounded interval.

### `<∙∙`

Creates a lower-bounded, upper-unbounded, and open interval from the given lower endpoint.

``` swift
@_transparent
	public static postfix func <∙∙ (lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-bounded, upper-unbounded, and open interval.

### `≥∙≥`

Creates a closed and bounded interval from the given endpoints that's iterated in reverse.

``` swift
@_transparent
	public static func ≥∙≥ (upperEndpoint: Self, lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.
  - lowerEndpoint: The given lower endpoint.

#### Returns

A closed and bounded interval that's iterated in reverse.

### `>∙≥`

Creates a lower-closed, upper-open, and bounded interval from the given endpoints that's iterated in reverse.

``` swift
@_transparent
	public static func >∙≥ (upperEndpoint: Self, lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.
  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-closed, upper-open, and bounded interval that's iterated in reverse.

### `≥∙>`

Creates a lower-open, upper-closed, and bounded interval from the given endpoints that's iterated in reverse.

``` swift
@_transparent
	public static func ≥∙> (upperEndpoint: Self, lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.
  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-open, upper-closed, and bounded interval that's iterated in reverse.

### `>∙>`

Creates an open and bounded interval from the given endpoints that's iterated in reverse.

``` swift
@_transparent
	public static func >∙> (upperEndpoint: Self, lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.
  - lowerEndpoint: The given lower endpoint.

#### Returns

An open and bounded interval that's iterated in reverse.

### `≥∙∙`

Creates a lower-open and -unbounded and upper-closed and -bounded interval from the given upper endpoint that's iterated in reverse.

``` swift
@_transparent
	public static postfix func ≥∙∙ (upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-open and -unbounded and right-closed and -bounded interval that's iterated in reverse.

### `>∙∙`

Creates a lower-unbounded, upper-bounded, and open interval from the given upper endpoint that's iterated in reverse.

``` swift
@_transparent
	public static postfix func >∙∙ (upperEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - upperEndpoint: The given upper endpoint.

#### Returns

A lower-unbounded, upper-bounded, and open interval that's iterated in reverse.

### `∙∙≥`

Creates a lower-closed and -bounded and upper-open and -unbounded interval from the given lower endpoint that's iterated in reverse.

``` swift
@_transparent
	public static prefix func ∙∙≥ (lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-closed and -bounded and upper-open and -unbounded interval that's iterated in reverse.

### `∙∙>`

Creates a lower-bounded, upper-unbounded, and open interval from the given lower endpoint that's iterated in reverse.

``` swift
@_transparent
	public static prefix func ∙∙> (lowerEndpoint: Self) -> Interval<Self> 
```

#### Parameters

  - lowerEndpoint: The given lower endpoint.

#### Returns

A lower-bounded, upper-unbounded, and open interval that's iterated in reverse.

## Requirements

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

Inspects if the value shares a common neighbor with the given other value.

``` swift
@inlinable
	func sharesCommonNeighbor(with other: Self) -> Bool
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are both right next to a 3rd value, `false` otherwise.
