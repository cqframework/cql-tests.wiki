This page documents current state of the Java Engine with respect to the published test scripts for both FHIRPath and the CQL specifications. This inventory was made based on testing status of the 3.7.0-SNAPSHOT.

# Test Groups

CQL Test Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/
Java Engine Test Source: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/

## CqlAggregateFunctionsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlAggregateFunctionsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlAggregateFunctionsTest.xml

Status on 3.7.0-SNAPSHOT build:

* No changes to test source

### Skipped Tests:

    None

## CqlAggregateTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlAggregateTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlAggregateTest.xml

Status on 3.7.0-SNAPSHOT build:

* No changes to test source

### Skipped Tests:

    "cql/CqlAggregateTest/AggregateTests/FactorialOfFive",
    "cql/CqlAggregateTest/AggregateTests/RolledOutIntervals",

## CqlArithmeticFunctionsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlArithmeticFunctionsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlArithmeticFunctionsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-a3abc39aedd2abaa5a858d94a0322aca961c077dba79dfc1e68583994d8fff88

### Skipped Tests:

    "cql/CqlArithmeticFunctionsTest/Divide/Divide1Q1Q",
    "cql/CqlArithmeticFunctionsTest/Ln/Ln1000D",
    "cql/CqlArithmeticFunctionsTest/Ln/Ln1000",
    "cql/CqlArithmeticFunctionsTest/Log/Log1Base1",
    "cql/CqlArithmeticFunctionsTest/MaxValue/DecimalMaxValue",
    "cql/CqlArithmeticFunctionsTest/MinValue/DecimalMinValue",
    "cql/CqlArithmeticFunctionsTest/MinValue/LongMinValue",
    "cql/CqlArithmeticFunctionsTest/Multiply/Multiply1CMBy2CM",
    "cql/CqlArithmeticFunctionsTest/Truncated Divide/TruncatedDivide10LBy3L",


## CqlComparisonOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlComparisonOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlComparisonOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-c72ddeed2a6ff94720861b159822b92cebaf3f8bcc9a815249bbab785f74da00

### Skipped Tests:

    "cql/CqlComparisonOperatorsTest/Equal/QuantityEqCM1M01",
    "cql/CqlComparisonOperatorsTest/Equivalent/EquivEqCM1M01",
    "cql/CqlComparisonOperatorsTest/Greater/GreaterM1CM1",
    "cql/CqlComparisonOperatorsTest/Greater/GreaterM1CM10",
    "cql/CqlComparisonOperatorsTest/Greater Or Equal/GreaterOrEqualM1CM1",
    "cql/CqlComparisonOperatorsTest/Greater Or Equal/GreaterOrEqualM1CM10",
    "cql/CqlComparisonOperatorsTest/Less/LessM1CM1",
    "cql/CqlComparisonOperatorsTest/Less/LessM1CM10",
    "cql/CqlComparisonOperatorsTest/Less Or Equal/LessOrEqualM1CM1",
    "cql/CqlComparisonOperatorsTest/Less Or Equal/LessOrEqualM1CM10",
    "cql/CqlComparisonOperatorsTest/Not Equal/QuantityNotEqCM1M01",

## CqlConditionalOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlConditionalOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlConditionalOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-8eec2a637c232b8ea18e062371e3e0dffdb9826034968d822000efe89c7ded68

### Skipped Tests:

    None

## CqlDateTimeOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlDateTimeOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlDateTimeOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* No changes

### Skipped Tests:

    "cql/CqlDateTimeOperatorsTest/Duration/DateTimeDurationBetweenYear",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DateTimeDurationBetweenUncertainAdd",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DateTimeDurationBetweenUncertainInterval",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DateTimeDurationBetweenUncertainInterval2",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DateTimeDurationBetweenUncertainMultiply",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DateTimeDurationBetweenUncertainSubtract",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DurationInDaysA",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/DurationInDaysAA",
    "cql/CqlDateTimeOperatorsTest/Uncertainty tests/TimeDurationBetweenHourDiffPrecision",

## CqlErrorsAndMessagingOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlErrorsAndMessagingOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlErrorsAndMessagingOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* No Changes

### Skipped Tests:

    None

## CqlIntervalOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlIntervalOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlIntervalOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-bd0d9104a06be39e95dd21258127e069ba78f105b087838312ad0a5589443715

### Skipped Tests:

    "cql/CqlIntervalOperatorsTest/Intersect/TestIntersectNull",
    "cql/CqlIntervalOperatorsTest/Intersect/TestIntersectNull1",
    "cql/CqlIntervalOperatorsTest/Intersect/TestIntersectNull2",
    "cql/CqlIntervalOperatorsTest/Intersect/TestIntersectNull3",
    "cql/CqlIntervalOperatorsTest/Intersect/TestIntersectNull4",
    "cql/CqlIntervalOperatorsTest/Expand/ExpandIntervalPer2",
    "cql/CqlIntervalOperatorsTest/Expand/ExpandPer0D1",
    "cql/CqlIntervalOperatorsTest/Expand/ExpandPer1",
    "cql/CqlIntervalOperatorsTest/Expand/ExpandPer2Days",
    "cql/CqlIntervalOperatorsTest/Expand/ExpandPerMinute",

## CqlListOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlListOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlListOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-f661922dc6014b9d60bd4416b512685ccc83dc8eb50366c0d7469340506472fc

### Skipped Tests:

    "cql/CqlListOperatorsTest/Contains/ContainsABNullHasNull",
    "cql/CqlListOperatorsTest/Distinct/DistinctANullANull",
    "cql/CqlListOperatorsTest/Distinct/DistinctNullNullNull",
    "cql/CqlListOperatorsTest/Equivalent/Equivalent123AndABC",
    "cql/CqlListOperatorsTest/Equivalent/Equivalent123AndString123",
    "cql/CqlListOperatorsTest/Equivalent/EquivalentABCAnd123",
    "cql/CqlListOperatorsTest/Flatten/FlattenListNullAndNull",
    "cql/CqlListOperatorsTest/In/InNullAnd1Null",
    "cql/CqlListOperatorsTest/In/InNullEmpty",
    "cql/CqlListOperatorsTest/IncludedIn/IncludedInNullRight",
    "cql/CqlListOperatorsTest/Includes/IncludesNullLeft",
    "cql/CqlListOperatorsTest/Includes/IncludesNullRight",
    "cql/CqlListOperatorsTest/IndexOf/IndexOfEmptyNull",
    "cql/CqlListOperatorsTest/IndexOf/IndexOfNullIn1Null",
    "cql/CqlListOperatorsTest/NotEqual/NotEqual123AndABC",
    "cql/CqlListOperatorsTest/NotEqual/NotEqual123AndString123",
    "cql/CqlListOperatorsTest/NotEqual/NotEqualABCAnd123",
    "cql/CqlListOperatorsTest/ProperContains/ProperContainsNullRightFalse",
    "cql/CqlListOperatorsTest/ProperContains/ProperContainsTimeNull",
    "cql/CqlListOperatorsTest/ProperIn/ProperInTimeNull",
    "cql/CqlListOperatorsTest/ProperlyIncludedIn/ProperlyIncludedInNulRight",
    "cql/CqlListOperatorsTest/ProperlyIncludes/ProperlyIncludesNullLeft",
    "cql/CqlListOperatorsTest/Union/UnionListNullAndListNull",

## CqlLogicalOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlLogicalOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlLogicalOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* No Changes

### Skipped Tests:

    None

## CqlNullologicalOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlNullologicalOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlNullologicalOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* No Changes

### Skipped Tests:

    None

## CqlStringOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlStringOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlStringOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-2f5467c212c1ee94aac6269a81cd3f929a00a3c8f37360b239b66ae56fb9edfb

### Skipped Tests:

    "cql/CqlStringOperatorsTest/toString tests/DateTimeToString3",

## CqlTypeOperatorsTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlTypeOperatorsTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlTypeOperatorsTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-d06ff577c74ef88139e03743b203bd8e13385bf0dd350e0982b146a2adf2201e

### Skipped Tests:

    "cql/CqlTypeOperatorsTest/As/AsQuantity",
    "cql/CqlTypeOperatorsTest/As/CastAsQuantity",
    "cql/CqlTypeOperatorsTest/Convert/StringToDateTimeMalformed",
    "cql/CqlTypeOperatorsTest/Convert/StringToIntegerError",
    "cql/CqlTypeOperatorsTest/ToDateTime/ToDateTimeDate",
    "cql/CqlTypeOperatorsTest/ToDateTime/ToDateTimeMalformed",
    "cql/CqlTypeOperatorsTest/ToDateTime/ToDateTimeTimeUnspecified",
    "cql/CqlTypeOperatorsTest/ToTime/ToTime2",
    "cql/CqlTypeOperatorsTest/ToTime/ToTime3",
    "cql/CqlTypeOperatorsTest/ToTime/ToTime4",
    "cql/CqlTypeOperatorsTest/ToTime/ToTimeMalformed",

## CqlTypesTest.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/CqlTypesTest.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/CqlTypesTest.xml

Status on 3.7.0-SNAPSHOT build:

* Changes: https://github.com/HL7/cql/pull/81/files#diff-78dab40ec78991614fdb686103f55584295ad1133e1d528867d91034ea3b048a

### Skipped Tests:

    "cql/CqlTypesTest/DateTime/DateTimeUncertain",
    "cql/CqlTypesTest/Time/TimeUpperBoundMillis",

## ValueLiteralsAndSelectors.xml

Publication Source: https://github.com/HL7/cql/blob/v1.5.2/tests/cql/ValueLiteralsAndSelectors.xml
Java Engine Tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/cql/ValueLiteralsAndSelectors.xml

Status on 3.7.0-SNAPSHOT build:

* No Changes

### Skipped Tests:

    "cql/ValueLiteralsAndSelectors/Boolean/BooleanFalse",
    "cql/ValueLiteralsAndSelectors/Boolean/BooleanTrue",
    "cql/ValueLiteralsAndSelectors/Decimal/Decimal10Pow28",
    "cql/ValueLiteralsAndSelectors/Decimal/DecimalNeg10Pow28",
    "cql/ValueLiteralsAndSelectors/Decimal/DecimalNegTenthStep",
    "cql/ValueLiteralsAndSelectors/Decimal/DecimalPos10Pow28",
    "cql/ValueLiteralsAndSelectors/Decimal/DecimalPosTenthStep",
    "cql/ValueLiteralsAndSelectors/Decimal/DecimalTenthStep",
    "cql/ValueLiteralsAndSelectors/Null/Null",

## tests-fhir-r4.xml (FHIRPath Tests)

Source of truth: https://github.com/FHIR/fhir-test-cases/blob/master/r5/fhirpath/tests-fhir-r5.xml
Java engine tests: https://github.com/cqframework/clinical_quality_language/blob/master/Src/java/engine-fhir/src/test/resources/org/hl7/fhirpath/r4/tests-fhir-r4.xml

* Changes: TODO

### Skipped Tests

    "r4/tests-fhir-r4/from-Zulip/(true and 'foo').empty()",
    "r4/tests-fhir-r4/from-Zulip/(true | 'foo').allTrue()",
    "r4/tests-fhir-r4/testAggregate/testAggregate1",
    "r4/tests-fhir-r4/testAggregate/testAggregate2",
    "r4/tests-fhir-r4/testAggregate/testAggregate3",
    "r4/tests-fhir-r4/testAggregate/testAggregate4",
    "r4/tests-fhir-r4/testAll/testAllTrue4",
    "r4/tests-fhir-r4/testCollectionBoolean/testCollectionBoolean2",
    "r4/tests-fhir-r4/testCollectionBoolean/testCollectionBoolean3",
    "r4/tests-fhir-r4/testCollectionBoolean/testCollectionBoolean4",
    "r4/tests-fhir-r4/testCollectionBoolean/testCollectionBoolean5",
    "r4/tests-fhir-r4/testCollectionBoolean/testCollectionBoolean6",
    "r4/tests-fhir-r4/testConformsTo/testConformsTo1",
    "r4/tests-fhir-r4/testConformsTo/testConformsTo2",
    "r4/tests-fhir-r4/testDistinct/testDistinct1",
    "r4/tests-fhir-r4/testDistinct/testDistinct2",
    "r4/tests-fhir-r4/testDistinct/testDistinct3",
    "r4/tests-fhir-r4/testDistinct/testDistinct5",
    "r4/tests-fhir-r4/testDistinct/testDistinct6",
    "r4/tests-fhir-r4/testDollar/testDollarOrderNotAllowed",
    "r4/tests-fhir-r4/testEquality/testEquality21",
    "r4/tests-fhir-r4/testEquality/testEquality22",
    "r4/tests-fhir-r4/testEquality/testEquality26",
    "r4/tests-fhir-r4/testEquality/testEquality27",
    "r4/tests-fhir-r4/testEquivalent/testEquivalent11",
    "r4/tests-fhir-r4/testEquivalent/testEquivalent17",
    "r4/tests-fhir-r4/testEquivalent/testEquivalent20",
    "r4/tests-fhir-r4/testEquivalent/testEquivalent21",
    "r4/tests-fhir-r4/testExclude/testExclude1",
    "r4/tests-fhir-r4/testExclude/testExclude2",
    "r4/tests-fhir-r4/testExclude/testExclude3",
    "r4/tests-fhir-r4/testExclude/testExclude4",
    "r4/tests-fhir-r4/testExtension/testExtension1",
    "r4/tests-fhir-r4/testExtension/testExtension2",
    "r4/tests-fhir-r4/testExtension/testExtension3",
    "r4/tests-fhir-r4/testFirstLast/testFirstLast1",
    "r4/tests-fhir-r4/testFirstLast/testFirstLast2",
    "r4/tests-fhir-r4/testGreaterThan/testGreaterThan26",
    "r4/tests-fhir-r4/testGreaterThan/testGreaterThan27",
    "r4/tests-fhir-r4/testGreatorOrEqual/testGreatorOrEqual26",
    "r4/tests-fhir-r4/testGreatorOrEqual/testGreatorOrEqual27",
    "r4/tests-fhir-r4/testIif/testIif1",
    "r4/tests-fhir-r4/testIif/testIif2",
    "r4/tests-fhir-r4/testIif/testIif3",
    "r4/tests-fhir-r4/testIif/testIif4",
    "r4/tests-fhir-r4/testIndexer/testIndexer1",
    "r4/tests-fhir-r4/testIntersect/testIntersect1",
    "r4/tests-fhir-r4/testIntersect/testIntersect2",
    "r4/tests-fhir-r4/testIntersect/testIntersect3",
    "r4/tests-fhir-r4/testIntersect/testIntersect4",
    "r4/tests-fhir-r4/testInvariants/extension('http://hl7.org/fhir/us/cqfmeasures/StructureDefinition/cqfm-scoring').exists() and extension('http://hl7.org/fhir/us/cqfmeasures/StructureDefinition/cqfm-scoring').value = 'ratio' implies group.population.where(code.coding.where(system = 'http://terminology.hl7.org/CodeSystem/measure-population').code = 'initial-population').count() in (1 | 2)",
    "r4/tests-fhir-r4/testLessOrEqual/testLessOrEqual26",
    "r4/tests-fhir-r4/testLessOrEqual/testLessOrEqual27",
    "r4/tests-fhir-r4/testLessThan/testLessThan26",
    "r4/tests-fhir-r4/testLessThan/testLessThan27",
    "r4/tests-fhir-r4/testLiterals/testDateGreaterThanDate",
    "r4/tests-fhir-r4/testLiterals/testDateNotEqualTimeMinute",
    "r4/tests-fhir-r4/testLiterals/testDateNotEqualTimeSecond",
    "r4/tests-fhir-r4/testLiterals/testDateNotEqualToday",
    "r4/tests-fhir-r4/testLiterals/testDateTimeGreaterThanDate1",
    "r4/tests-fhir-r4/testLiterals/testLiteralDateTimeTZGreater",
    "r4/tests-fhir-r4/testLiterals/testLiteralDateTimeTZLess",
    "r4/tests-fhir-r4/testLiterals/testLiteralDecimalGreaterThanIntegerTrue",
    "r4/tests-fhir-r4/testLiterals/testLiteralDecimalLessThanInteger",
    "r4/tests-fhir-r4/testLiterals/testLiteralDecimalLessThanInvalid",
    "r4/tests-fhir-r4/testMatches/testMatchesSingleLineMode1",
    "r4/tests-fhir-r4/testMatches/testMatchesWithinUrl1",
    "r4/tests-fhir-r4/testNEquality/testNEquality15",
    "r4/tests-fhir-r4/testNEquality/testNEquality16",
    "r4/tests-fhir-r4/testNEquality/testNEquality20",
    "r4/tests-fhir-r4/testNEquality/testNEquality21",
    "r4/tests-fhir-r4/testNEquality/testNEquality24",
    "r4/tests-fhir-r4/testNotEquivalent/testNotEquivalent13",
    "r4/tests-fhir-r4/testNotEquivalent/testNotEquivalent17",
    "r4/tests-fhir-r4/testNotEquivalent/testNotEquivalent20",
    "r4/tests-fhir-r4/testNotEquivalent/testNotEquivalent21",
    "r4/tests-fhir-r4/testNow/testNow1",
    "r4/tests-fhir-r4/testNow/testNow2",
    "r4/tests-fhir-r4/testNow/testNow3",
    "r4/tests-fhir-r4/testPower/testPower3",
    "r4/tests-fhir-r4/testPrecedence/testPrecedence3",
    "r4/tests-fhir-r4/testPrecedence/testPrecedence4",
    "r4/tests-fhir-r4/testQuantity/testQuantity1",
    "r4/tests-fhir-r4/testQuantity/testQuantity2",
    "r4/tests-fhir-r4/testQuantity/testQuantity3",
    "r4/tests-fhir-r4/testQuantity/testQuantity4",
    "r4/tests-fhir-r4/testQuantity/testQuantity5",
    "r4/tests-fhir-r4/testQuantity/testQuantity6",
    "r4/tests-fhir-r4/testQuantity/testQuantity7",
    "r4/tests-fhir-r4/testQuantity/testQuantity8",
    "r4/tests-fhir-r4/testQuantity/testQuantity9",
    "r4/tests-fhir-r4/testQuantity/testQuantity10",
    "r4/tests-fhir-r4/testQuantity/testQuantity11",
    "r4/tests-fhir-r4/testRepeat/testRepeat1",
    "r4/tests-fhir-r4/testRepeat/testRepeat2",
    "r4/tests-fhir-r4/testRepeat/testRepeat3",
    "r4/tests-fhir-r4/testRepeat/testRepeat4",
    "r4/tests-fhir-r4/testSelect/testSelect1",
    "r4/tests-fhir-r4/testSingle/testSingle2",
    "r4/tests-fhir-r4/testSkip/testSkip1",
    "r4/tests-fhir-r4/testSkip/testSkip3",
    "r4/tests-fhir-r4/testSqrt/testSqrt2",
    "r4/tests-fhir-r4/testSubSetOf/testSubSetOf1",
    "r4/tests-fhir-r4/testSubSetOf/testSubSetOf2",
    "r4/tests-fhir-r4/testSuperSetOf/testSuperSetOf1",
    "r4/tests-fhir-r4/testSuperSetOf/testSuperSetOf2",
    "r4/tests-fhir-r4/testTail/testTail1",
    "r4/tests-fhir-r4/testTail/testTail2",
    "r4/tests-fhir-r4/testTake/testTake2",
    "r4/tests-fhir-r4/testTake/testTake3",
    "r4/tests-fhir-r4/testTake/testTake4",
    "r4/tests-fhir-r4/testTimeOfDay/testTimeOfDay1",
    "r4/tests-fhir-r4/testToChars/testToChars1",
    "r4/tests-fhir-r4/testToday/testToday1",
    "r4/tests-fhir-r4/testToday/testToday2",
    "r4/tests-fhir-r4/testToday/testToday3",
    "r4/tests-fhir-r4/testToInteger/testToInteger4",
    "r4/tests-fhir-r4/testTrace/testTrace2",
    "r4/tests-fhir-r4/testType/testType1",
    "r4/tests-fhir-r4/testType/testType2",
    "r4/tests-fhir-r4/testType/testType3",
    "r4/tests-fhir-r4/testType/testType4",
    "r4/tests-fhir-r4/testType/testType6",
    "r4/tests-fhir-r4/testType/testType9",
    "r4/tests-fhir-r4/testType/testType10",
    "r4/tests-fhir-r4/testType/testType13",
    "r4/tests-fhir-r4/testType/testType14",
    "r4/tests-fhir-r4/testType/testType15",
    "r4/tests-fhir-r4/testType/testType16",
    "r4/tests-fhir-r4/testType/testType18",
    "r4/tests-fhir-r4/testType/testType19",
    "r4/tests-fhir-r4/testType/testType20",
    "r4/tests-fhir-r4/testType/testType21",
    "r4/tests-fhir-r4/testType/testType22",
    "r4/tests-fhir-r4/testType/testType23",
    "r4/tests-fhir-r4/testTypes/testBooleanLiteralConvertsToQuantity",
    "r4/tests-fhir-r4/testTypes/testBooleanLiteralIsNotSystemQuantity",
    "r4/tests-fhir-r4/testTypes/testDecimalLiteralIsNotQuantity",
    "r4/tests-fhir-r4/testTypes/testDecimalLiteralToDecimal",
    "r4/tests-fhir-r4/testTypes/testDecimalLiteralToIntegerIsEmpty",
    "r4/tests-fhir-r4/testTypes/testIntegerLiteralIsSystemInteger",
    "r4/tests-fhir-r4/testTypes/testIntegerLiteralToInteger",
    "r4/tests-fhir-r4/testTypes/testQuantityLiteralWeekToString",
    "r4/tests-fhir-r4/testTypes/testStringDecimalLiteralIsNotSystemQuantity",
    "r4/tests-fhir-r4/testTypes/testStringIntegerLiteralIsNotQuantity",
    "r4/tests-fhir-r4/testTypes/testStringLiteralToString",
    "r4/tests-fhir-r4/testTypes/testStringQuantityWeekConvertsToQuantityFalse",
    "r4/tests-fhir-r4/testUnion/testUnion4",
    "r4/tests-fhir-r4/testUnion/testUnion5",
    "r4/tests-fhir-r4/testUnion/testUnion8",
    "r4/tests-fhir-r4/testVariables/testVariables1",
    "r4/tests-fhir-r4/testVariables/testVariables2",
    "r4/tests-fhir-r4/testVariables/testVariables3",
    "r4/tests-fhir-r4/testVariables/testVariables4",
    "r4/tests-fhir-r4/testWhere/testWhere2",
    "r4/tests-fhir-r4/testWhere/testWhere3",
    "r4/tests-fhir-r4/testWhere/testWhere4");
