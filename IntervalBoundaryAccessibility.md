# IntervalBoundaryAccessibility

This file contains the definitaion of `IntervalBoundaryAccessibility` and `IntervalBoundaryAvailability` structs. The structs are defined ouside of the `Interval` generic struct, because boundaries are universal across all intervals, and not bound by the interval's member's type.
A boundary, either closed or open.

``` swift
public enum IntervalBoundaryAccessibility: String 
```

## Inheritance

`String`

## Initializers

### `init(availability:)`

Adapts the boundary from the "inclusive"/"exclusive" spelling to the "closed"/"open" spelling.

``` swift
@inlinable
	public init(availability boundaryAvailability: IntervalBoundaryAvailability) 
```

#### Parameters

  - boundaryAvailability: The given "inclusive"/"exclusive" spelling.

## Enumeration Cases

### `closed`

A closed boundary

``` swift
case closed
```

### `open`

An open boundary

``` swift
case open
```
