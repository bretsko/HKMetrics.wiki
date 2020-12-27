# HKQuantityMetric

HKQuantityTypeIdentifier

``` swift
public enum HKQuantityMetric
```

## Inheritance

`HKMetricT`, `Str`

## Nested Type Aliases

### `HKObjType`

``` swift
typealias HKObjType = HKQuantityType
```

## Enumeration Cases

### `bodyMassIndex`

``` swift
case bodyMassIndex
```

### `bodyFatPercentage`

Scalar(Percent, 0.0 - 1.0), Discrete

``` swift
case bodyFatPercentage
```

### `height`

Length, Discrete

``` swift
case height
```

### `bodyMass`

Mass, Discrete

``` swift
case bodyMass
```

### `leanBodyMass`

Mass,Discrete

``` swift
case leanBodyMass
```

### `waistCircumference`

Length, Discrete

``` swift
case waistCircumference
```

### `stepCount`

Scalar(Count),Cumulative

``` swift
case stepCount
```

### `distanceWalkingRunning`

Length, Cumulative

``` swift
case distanceWalkingRunning
```

### `distanceCycling`

Length, Cumulative

``` swift
case distanceCycling
```

### `distanceWheelchair`

Length, Cumulative

``` swift
case distanceWheelchair
```

### `basalEnergyBurned`

Energy, Cumulative

``` swift
case basalEnergyBurned
```

### `activeEnergyBurned`

Energy, Cumulative

``` swift
case activeEnergyBurned
```

### `flightsClimbed`

Scalar(Count),Cumulative

``` swift
case flightsClimbed
```

### `nikeFuel`

Scalar(Count),Cumulative

``` swift
case nikeFuel
```

### `appleExerciseTime`

Time Cumulative

``` swift
case appleExerciseTime
```

### `pushCount`

Scalar(Count),Cumulative

``` swift
case pushCount
```

### `distanceSwimming`

Length, Cumulative

``` swift
case distanceSwimming
```

### `swimmingStrokeCount`

Scalar(Count),Cumulative

``` swift
case swimmingStrokeCount
```

### `vo2Max`

ml/(kg\*min)Discrete

``` swift
case vo2Max
```

### `distanceDownhillSnowSports`

Length, Cumulative

``` swift
case distanceDownhillSnowSports
```

### `appleStandTime`

Time,Cumulative

``` swift
case appleStandTime
```

### `heartRate`

Scalar(Count)/Time, Discrete

``` swift
case heartRate
```

### `bodyTemperature`

Temperature,  Discrete

``` swift
case bodyTemperature
```

### `basalBodyTemperature`

Basal Body Temperature, Discrete

``` swift
case basalBodyTemperature
```

### `bloodPressureSystolic`

Pressure,  Discrete

``` swift
case bloodPressureSystolic
```

### `bloodPressureDiastolic`

Pressure,  Discrete

``` swift
case bloodPressureDiastolic
```

### `respiratoryRate`

Scalar(Count)/Time, Discrete

``` swift
case respiratoryRate
```

### `restingHeartRate`

Scalar(Count)/Time, Discrete

``` swift
case restingHeartRate
```

### `walkingHeartRateAverage`

Scalar(Count)/Time, Discrete

``` swift
case walkingHeartRateAverage
```

### `heartRateVariabilitySDNN`

Time (ms), Discrete

``` swift
case heartRateVariabilitySDNN
```

### `oxygenSaturation`

Scalar (Percent, 0.0 - 1.0,  Discrete

``` swift
case oxygenSaturation
```

### `peripheralPerfusionIndex`

Scalar(Percent, 0.0 - 1.0),  Discrete

``` swift
case peripheralPerfusionIndex
```

### `bloodGlucose`

Mass/Volume,  Discrete

``` swift
case bloodGlucose
```

### `numberOfTimesFallen`

Scalar(Count),Cumulative

``` swift
case numberOfTimesFallen
```

### `electrodermalActivity`

Conductance,  Discrete

``` swift
case electrodermalActivity
```

### `inhalerUsage`

Scalar(Count),Cumulative

``` swift
case inhalerUsage
```

### `insulinDelivery`

Pharmacology (IU) Cumulative

``` swift
case insulinDelivery
```

### `bloodAlcoholContent`

Scalar(Percent, 0.0 - 1.0),  Discrete

``` swift
case bloodAlcoholContent
```

### `forcedVitalCapacity`

Volume,    Discrete

``` swift
case forcedVitalCapacity
```

### `forcedExpiratoryVolume1`

Volume,    Discrete

``` swift
case forcedExpiratoryVolume1
```

### `peakExpiratoryFlowRate`

Volume/Time,  Discrete

``` swift
case peakExpiratoryFlowRate
```

### `environmentalAudioExposure`

Pressure,  Cumulative

``` swift
case environmentalAudioExposure
```

### `headphoneAudioExposure`

Pressure,  Cumulative

``` swift
case headphoneAudioExposure
```

### `dietaryFatTotal`

Mass, Cumulative

``` swift
case dietaryFatTotal
```

### `dietaryFatPolyunsaturated`

Mass, Cumulative

``` swift
case dietaryFatPolyunsaturated
```

### `dietaryFatMonounsaturated`

Mass, Cumulative

``` swift
case dietaryFatMonounsaturated
```

### `dietaryFatSaturated`

Mass, Cumulative

``` swift
case dietaryFatSaturated
```

### `dietaryCholesterol`

Mass, Cumulative

``` swift
case dietaryCholesterol
```

### `dietarySodium`

Mass, Cumulative

``` swift
case dietarySodium
```

### `dietaryCarbohydrates`

Mass, Cumulative

``` swift
case dietaryCarbohydrates
```

### `dietaryFiber`

Mass, Cumulative

``` swift
case dietaryFiber
```

### `dietarySugar`

Mass, Cumulative

``` swift
case dietarySugar
```

### `dietaryEnergyConsumed`

Energy, Cumulative

``` swift
case dietaryEnergyConsumed
```

### `dietaryProtein`

Mass, Cumulative

``` swift
case dietaryProtein
```

### `dietaryVitaminA`

Mass, Cumulative

``` swift
case dietaryVitaminA
```

### `dietaryVitaminB6`

Mass, Cumulative

``` swift
case dietaryVitaminB6
```

### `dietaryVitaminB12`

Mass, Cumulative

``` swift
case dietaryVitaminB12
```

### `dietaryVitaminC`

Mass, Cumulative

``` swift
case dietaryVitaminC
```

### `dietaryVitaminD`

Mass, Cumulative

``` swift
case dietaryVitaminD
```

### `dietaryVitaminE`

Mass, Cumulative

``` swift
case dietaryVitaminE
```

### `dietaryVitaminK`

Mass, Cumulative

``` swift
case dietaryVitaminK
```

### `dietaryCalcium`

Mass, Cumulative

``` swift
case dietaryCalcium
```

### `dietaryIron`

Mass, Cumulative

``` swift
case dietaryIron
```

### `dietaryThiamin`

Mass, Cumulative

``` swift
case dietaryThiamin
```

### `dietaryRiboflavin`

Mass, Cumulative

``` swift
case dietaryRiboflavin
```

### `dietaryNiacin`

Mass, Cumulative

``` swift
case dietaryNiacin
```

### `dietaryFolate`

Mass, Cumulative

``` swift
case dietaryFolate
```

### `dietaryBiotin`

Mass, Cumulative

``` swift
case dietaryBiotin
```

### `dietaryPantothenicAcid`

Mass, Cumulative

``` swift
case dietaryPantothenicAcid
```

### `dietaryPhosphorus`

Mass, Cumulative

``` swift
case dietaryPhosphorus
```

### `dietaryIodine`

Mass, Cumulative

``` swift
case dietaryIodine
```

### `dietaryMagnesium`

Mass, Cumulative

``` swift
case dietaryMagnesium
```

### `dietaryZinc`

Mass, Cumulative

``` swift
case dietaryZinc
```

### `dietarySelenium`

Mass, Cumulative

``` swift
case dietarySelenium
```

### `dietaryCopper`

Mass, Cumulative

``` swift
case dietaryCopper
```

### `dietaryManganese`

Mass, Cumulative

``` swift
case dietaryManganese
```

### `dietaryChromium`

Mass, Cumulative

``` swift
case dietaryChromium
```

### `dietaryMolybdenum`

Mass, Cumulative

``` swift
case dietaryMolybdenum
```

### `dietaryChloride`

Mass, Cumulative

``` swift
case dietaryChloride
```

### `dietaryPotassium`

Mass, Cumulative

``` swift
case dietaryPotassium
```

### `dietaryCaffeine`

Mass, Cumulative

``` swift
case dietaryCaffeine
```

### `dietaryWater`

Volume, Cumulative

``` swift
case dietaryWater
```

### `uvExposure`

Scalar (Count), Discrete

``` swift
case uvExposure
```

## Properties

### `id`

``` swift
var id: HKQuantityTypeIdentifier
```

### `type`

``` swift
var type: HKQuantityType
```

### `hkMetric`

``` swift
var hkMetric: HKMetric
```
