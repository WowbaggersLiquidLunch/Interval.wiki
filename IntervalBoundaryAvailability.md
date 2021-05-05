# IntervalBoundaryAvailability

A boundary, either inclusive or exclusive.

``` swift
public enum IntervalBoundaryAvailability: String 
```

## Inheritance

`String`

## Initializers

### `init(accessibility:)`

Adapts the boundary from the "closed"/"open" spelling to the "inclusive"/"exclusive" spelling.

``` swift
@inlinable
	public init(accessibility boundaryAccessibility: IntervalBoundaryAccessibility) 
```

#### Parameters

  - boundaryAccessibility: The given "closed"/"open" spelling.

## Enumeration Cases

### `inclusive`

An inclusive boundary.

``` swift
case inclusive
```

### `exclusive`

An exclusive boundary.

``` swift
case exclusive
```
