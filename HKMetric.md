# HKMetric

all kinds of metrics which can be stored in HealthKit

``` swift
public enum HKMetric
```

## Inheritance

`HasStrP`, `Hashable`, `StrConvertibleP`

## Initializers

### `init?(_:)`

``` swift
public init?(_ str: Str)
```

## Enumeration Cases

### `quantity`

Represents types of HKQuantitySample, quantity measurement

``` swift
case quantity(: HKQuantityMetric)
```

### `category`

Represent a type of HKCategorySample
Category samples are samples that can be categorized into an enum of concrete values

``` swift
case category(: HKCategoryMetric)
```

### `correlation`

Represents a type of HKCorrelation, a collection of correlated objects (more details in docs)

``` swift
case correlation(: HKCorrelationMetric)
```

### `characteristic`

Represents a type of object that describes a characteristic of the user, such as date of birth

``` swift
case characteristic(: HKCharacteristicMetric)
```

## Properties

### `descr`

``` swift
var descr: String
```

### `str`

``` swift
var str: Str
```

### `type`

``` swift
var type: HKObjectType
```
