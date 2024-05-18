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

