# Interval.Endpoint

An endpoint's style, either bounded or unbounded.

``` swift
public enum Endpoint: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `bounded`

A bounded endpoint with a value of `Member` type.

``` swift
case bounded(_ value: Member)
```

### `unbounded`

An unbounded endpoint.

``` swift
case unbounded
```
