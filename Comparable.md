# Extensions on Comparable

## Methods

### `borders(on:)`

Inspects if the value is right next to the given other value.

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

Inspects if the value shares a common neighbor with the given other value.

``` swift
@inlinable
	public func sharesCommonNeighbor(with other: Self) -> Bool 
```

> 

#### Parameters

  - other: The given other value.

#### Returns

`true` if the 2 values are both right next to a 3rd value, `false` otherwise.
