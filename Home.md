# Types

  - [IntervalBoundaryAccessibility](./IntervalBoundaryAccessibility):
    This file contains the definitaion of `IntervalBoundaryAccessibility` and `IntervalBoundaryAvailability` structs. The structs are defined ouside of the `Interval` generic struct, because boundaries are universal across all intervals, and not bound by the interval's member's type.
    A boundary, either closed or open.
  - [IntervalBoundaryAvailability](./IntervalBoundaryAvailability):
    A boundary, either inclusive or exclusive.
  - [Interval.Endpoint](./Interval_Endpoint):
    An endpoint's style, either bounded or unbounded.
  - [Interval](./Interval):
    This file contains the definition of the `Interval` generic struct, along with its extensions. Extensions of `IntervalMember` that closely relate to `Interval` are also contained within, but potentially will be moved into their own files.
    An interval.

# Protocols

  - [Countable](./Countable):
    This file defines and provides default implementation for `Countable`, and conforms `BinaryInteger` types in the standard library to it.
    A type representing members of a countable set.
  - [IntervalMember](./IntervalMember):
    A type that can be accepted by `Interval` as its `Member`.

# Operators

  - [≥∙≥](./%E2%89%A5%E2%88%99%E2%89%A5)
  - [≥∙\>](./%E2%89%A5%E2%88%99%3E)
  - [≤∙≤](./%E2%89%A4%E2%88%99%E2%89%A4)
  - [≤∙\<](./%E2%89%A4%E2%88%99%3C)
  - [∩](./%E2%88%A9)
  - [∌](./%E2%88%8C)
  - [∋](./%E2%88%8B)
  - [∉](./%E2%88%89)
  - [∈](./%E2%88%88)
  - [\>∙≥](./%3E%E2%88%99%E2%89%A5)
  - [\>∙\>](./%3E%E2%88%99%3E)
  - [\<∙≤](./%3C%E2%88%99%E2%89%A4)
  - [\<∙\<](./%3C%E2%88%99%3C)
  - [∙∙≥](./%E2%88%99%E2%88%99%E2%89%A5)
  - [∙∙≤](./%E2%88%99%E2%88%99%E2%89%A4)
  - [∙∙\>](./%E2%88%99%E2%88%99%3E)
  - [∙∙\<](./%E2%88%99%E2%88%99%3C)
  - [≥∙∙](./%E2%89%A5%E2%88%99%E2%88%99)
  - [≤∙∙](./%E2%89%A4%E2%88%99%E2%88%99)
  - [\>∙∙](./%3E%E2%88%99%E2%88%99)
  - [\<∙∙](./%3C%E2%88%99%E2%88%99)

# Extensions

  - [Comparable](./Comparable)
