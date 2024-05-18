# Tests discussed

### TestCollapseNull
Interval(null,null) should not appear in tests; further, collapse on interval<any> should not be tested as it is illegal

###
TestNullElement1
`null contains 5`

In1Null
`1 in null`

Could be ambiguous or could be chosen List because `Interval<Any>` should be avoided?

### Mixed operand list of strings and list of integers
- EquivalentABCAnd123
- Equivalent123AndABC
- Equivalent123AndString123
- NotEqualABCAnd123
- NotEqual123AndABC
- NotEqual123AndString123

### CodeToConcept1

`Concept {
codes: Code { code: '8480-6' }
}`

The expectation requires list promotion to be on to turn `Code` into a list.  Recommend wrapping Code in { }


### Long literals             
- Decimal10Pow28ToZeroOneStepDecimalMaxValue
- DecimalPos10Pow28ToZeroOneStepDecimalMaxValue
- DecimalNeg10Pow28ToZeroOneStepDecimalMinValue

Spec is explicit about 28 digits for decimals.  These have 36

### Interval[null, null] except Interval[null, null]

Ambiguous; null intervals; bad test

### DescendentsEmptyList

Nobody implements this; it should be an external function in FHIRHelpers

### EqualNullNull

Spec states nulls are equal for list equality; expectation should be true

### ReplaceMatchesSpaces

First argument should have 4 backslashes; consider removing this regex function from the spec entirely

### All rounding tests

In CQL Spec version 2 or a revision we need to pick well documented rounding algorith e.g. away from zero, midpoint, bankers, etc.  maybe ISO/ANSI/IEEE specced algorithm.  Then rewrite all tests to use that algorithm.

### ExpandPerHour

Spec explicitly contradicts the test with this exact example.  Spec has a different expectation.

### ExpandPer1

This does not compile.

### ProperContainsTimeNull

`{ @T15:59:59.999, @T20:59:59.999, @T20:59:49.999 } properly includes @T15:59:59`
The spec says seconds and milliseconds are combined; should date time comparison still return null when milliseconds are absent or are seconds without milliseconds treated as .000

Also applies to ProperInTimeNull

### List Proper Contains Element

Should this even be a thing, because proper means nothing for this overload

### Sorts on dates w/ varying precisions

SortDatesAsc
SortDatesDesc

We have to assert only that elements w/ same precision are ordered relative to each other, but a deterministic sort is not defined in the spec.

### Uncertainty

Consensus is that we need properly typed uncertainty, e.g., return an interval instead of an integer.  The concept of uncertainty creates implementer burden without a clear use case.  This can be addressed in cql v2.


