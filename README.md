KosherSwift Zmanim API
=====================

This Zmanim library is an API for a specialized calendar that can calculate different astronomical
times including sunrise and sunset and Jewish _zmanim_ or religious times for prayers and other
Jewish religious duties.

For non religious astronomical / solar
calculations use the [AstronomicalCalendar](./Sources/KosherSwift/AstronomicalCalendar.swift).

The ZmanimCalendar contains the most common zmanim or religious time calculations. For a much more
extensive list of _zmanim_ use the ComprehensiveZmanimCalendar (called ComplexZmanimCalendar before KosherSwift was updated to KosherJava 3.1).
This class contains the main functionality of the Zmanim library.

For a basic set of instructions on the use of the API, see [How to Use the Zmanim API](https://kosherjava.com/zmanim-project/how-to-use-the-zmanim-api/), [zmanim code samples](https://kosherjava.com/tag/code-sample/) and the [KosherJava FAQ](https://kosherjava.com/tag/faq/). See the <a href="https://kosherjava.com">KosherJava Zmanim site</a> for additional information.

# Get Started
Add KosherSwift as a dependency to your project:

Copy this line:
```
https://github.com/Elyahu41/KosherSwift.git
```
Go to [Package Dependencies](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app) in Xcode and search for this repository and add it!

How To Use This API
-------
Once you have added this project, you can go to any file/viewcontroller and import the framework:
```Swift
import KosherSwift
```
Then, it is as simple as instantiating a class and calling it's methods:
```Swift
let jewishCalendar = JewishCalendar() // by default it is set to today's date
print(jewishCalendar.getJewishMonth()) // This will print the jewish month as a number, so Nissan will be 8. See the JewishCalendar class for more details

// To check for holidays/yom tovs, you can use the built in methods of the jewish calendar:
if jewishCalendar.isPesach() {
print("Today is Passover!")
}
// or you can check it yourself with the getYomTovIndex() method just like in KosherJava:
if jewishCalendar.getYomTovIndex() == JewishCalendar.PESACH {
print("Today is Passover!")
}
```
For sunrise and sunset times, you will need a GeoLocation object. Then, you will need to pass that into the AstronomicalCalendar class like so:
```Swift
let geoLocation = GeoLocation(locationName: "Lakewood, NJ", latitude: 40.08213, longitude: -74.20970, timeZone: TimeZone(identifier: "America/New_York")!)
// The locationName string can be left empty if you'd like. There is also a constructor for elevation to be added.
// There are four Sunrise/Sunset calculators in this API: the NOAACalculator (the default), the SPACalculator (NREL's Solar Position Algorithm), the MeeusCalculator and the legacy SunTimesCalculator.
let cal = AstronomicalCalendar(geoLocation: geoLocation)
// To use the SPACalculator:
// cal.setAstronomicalCalculator(astronomicalCalculator: SPACalculator())
let sunrise = cal.getSunrise() // This will return a nullable Date? object
```
For zmanim, you will do the same thing, just use the ComprehensiveZmanimCalendar or ZmanimCalendar classes:
```Swift
let geoLocation = GeoLocation(locationName: "Lakewood, NJ", latitude: 40.08213, longitude: -74.20970, timeZone: TimeZone(identifier: "America/New_York")!)
let cal = ComprehensiveZmanimCalendar(geoLocation: geoLocation)
let sofZmanShmaGra = cal.getSofZmanShmaGRA() // This will return a nullable Date? object
```
If you want to calculate a zman for a certain date, set the date as a `LocalDate` (a date without a time or time zone, like
KosherJava's `java.time.LocalDate`):
```Swift
let geoLocation = GeoLocation(locationName: "", latitude: 40.08213, longitude: -74.20970, timeZone: TimeZone(identifier: "America/New_York")!)
let calendar = ComprehensiveZmanimCalendar(geoLocation: geoLocation) // Timezone is kept track of inside these classes with the geolocation
calendar.setLocalDate(localDate: LocalDate(year: 2023, month: 1, day: 1))
let sunrise = calendar.getSunrise()
// Setting workingDate to a Date still works: the calendar uses the day it falls on in the location's time zone. For example:
var januaryFirst = DateComponents()
januaryFirst.year = 2023
januaryFirst.month = 1
januaryFirst.day = 1
        
calendar.workingDate = gregorianCalendar.date(from: januaryFirst)!
let shaahZmanis = calendar.getShaahZmanisGRA() // the length of a sha'ah zmanis in seconds, as a TimeInterval? (nil if it can't be calculated)
```
For converting any of the data in this API to hebrew, look at the HebrewDateFormatter class:
```Swift
let jewishCalendar = JewishCalendar()
let hebrewDateFormatter = HebrewDateFormatter()
print(hebrewDateFormatter.formatMonth(jewishCalendar: jewishCalendar)) // prints "Nissan"
hebrewDateFormatter.hebrewFormat = true
print(hebrewDateFormatter.formatMonth(jewishCalendar: jewishCalendar)) // prints "ניסן"
```
Look at the TefilaRules class for methods that use the JewishCalendar to tell you which prayers to say:
```Swift
let jewishCalendar = JewishCalendar()
let tefilaRules = TefilaRules()
tefilaRules.isVeseinTalUmatarRecited(jewishCalendar: jewishCalendar) // returns true or false depending on the DAY of the year
```
There are also convenience Classes brought over from KosherJava but updated for Swift:
```Swift
let formatter = ZmanimFormatter(timeZone: TimeZone(identifier: "America/New_York")!) // Formats Dates and durations (TimeInterval)
formatter.formatDate(date: Date()) // "h:mm:ss" by default; see setDateTimeFormat(dateTimeFormat:)
formatter.format(duration: calendar.getShaahZmanisGRA()) // a duration such as "1:06:07"
ZmanimFormatter.toXML(astronomicalCalendar: calendar) // all of the calendar's zmanim as XML (or toJSON)

let zman = Zman(zman: Date(), label: "Sunrise") // A wrapper class for zmanim that is mostly intended to allow sorting collections of astronomical times.
zman.description = "This is the time for sunrise."

// or use it sort your list of zmanim like so:

let early = Date()
let later = early.addingTimeInterval(3600)
        
let array = [Zman(zman: later, label: "Later"), Zman(zman: early, label: "Earlier")]        
let sorted = array.sorted(by: Zman.dateOrder)
```
Making Your Own Methods
-------
If you want to add onto what is already available in KosherSwift, Swift has a powerful feature called extensions that lets you do just that!
For example, if you wanted to make a method that gives you a jewishCalendar object set to the first day of the jewish month, you could do this:
```Swift
public extension JewishCalendar {
    func getFirstDayOfJewishMonth(jewishCalendar:JewishCalendar) -> JewishCalendar {
        let firstDayOfMonth = jewishCalendar
        jewishCalendar.setJewishDayOfMonth(dayOfMonth: 1)
        return firstDayOfMonth
    }
}
```
The same goes for zmanim! If you want to create your own zmanim, it would look like this:
```Swift
public extension ComprehensiveZmanimCalendar {

    // for regular minutes (offsets are TimeIntervals in seconds)
    func getTzais45() -> Date?  {
        return AstronomicalCalendar.getTimeOffset(time: getSunsetBasedOnElevationSetting(), offset: 45 * AstronomicalCalendar.MINUTE_SECONDS)
    }
    
    // for degrees
    func getTzais8PointSevenDegrees() -> Date? {
        return getSunsetOffsetByDegrees(offsetZenith: AstronomicalCalendar.GEOMETRIC_ZENITH + 8.7)
    }
    
    // for seasonal times
    func getTwoSeasonalHoursIntoTheDay() -> Date? {
        guard let seasonalHour = getTemporalHour() else { return nil }
        // it is preferred to use getTimeOffset because it will handle nil values
        return AstronomicalCalendar.getTimeOffset(time: getSunriseBasedOnElevationSetting(), offset: seasonalHour * 2)
    }
}
```

Things To Keep In Mind
-------
KosherSwift is very similar to KosherJava as it has brought over almost all of it's methods to Swift. I have tried to keep the code as similar as possible to the original repository, because I personally wanted to bring over my Java code from my android project to iOS without having to refactor almost all of the code. However, as much as I tried to keep them similar, there are still big differences in the inner workings of the classes. For starters, the Calendar class in Swift does not contain a time in milliseconds to keep track of time, it only contains functions that can create a date. So everywhere there would be a need to use a Calendar has been replaced with a Date. If you look inside the code of the classes, there is a workingDate variable that can be changed instead of a calendar class.

The zmanim calendars work on a `LocalDate` like KosherJava 3.1, so the day calculated never depends on the time of day of a `Date`. Durations such as a sha'ah zmanis are `TimeInterval?` seconds instead of milliseconds, and are nil when they can't be calculated.

KosherSwift is tested against values generated by KosherJava itself (see `tools/golden`): over 400,000 zmanim for 12 locations agree with KosherJava to within a microsecond, the raw sunrise, sunset and solar position values of all four calculators to within 1e-11, and about 3 million Hebrew calendar, tefila rules and formatter values exactly.

Where KosherJava throws an exception (an invalid latitude, a calculation a calculator can't do, a date before Daf Yomi started), KosherSwift never crashes the app: it returns nil or NaN, or leaves the value unchanged, and reports a warning to `KosherSwiftWarnings`. By default the warnings are logged as errors in the unified log (subsystem "KosherSwift"), so they stand out in Xcode's console. You can handle them yourself, or stop in the debugger in debug builds:
```Swift
KosherSwiftWarnings.handler = { warning in
    print("KosherSwift: \(warning)") // or send it to your logging / analytics
}
KosherSwiftWarnings.stopInDebugBuilds = true // assertionFailure in debug builds only
```

Otherwise, most methods have been tried and tested, however, if you come accross a method that is not working correctly, please create a issue or (more preferably) a pull request.

License
-------
The library is released under the [LGPL 2.1 license](https://kosherjava.com/2011/05/09/kosherjava-zmanim-api-released-under-the-lgpl-license/).

Ports to Other Languages
------------------------
The KosherJava Zmanim API has been ported to the following languages.
#### Up To Date with KosherJava 3.1.0
* Java (original repo) - https://github.com/KosherJava/zmanim/
* .NET - https://github.com/Elyahu41/Kosher.Zmanim.NET ✅
* JavaScript / TypeScript - https://github.com/BehindTheMath/KosherZmanim ✅
* PHP - https://github.com/zachweix/PhpZmanim/ ✅
* Rust - https://github.com/dickermoshe/rust-zmanim-project ✅
* Swift - https://github.com/Elyahu41/KosherSwift (You are here) ✅

#### Not Yet Known to Be Up to Date
* C - https://github.com/yparitcher/libzmanim
* Dart / Flutter - https://github.com/yakir8/kosher_dart
* Go - https://github.com/vlipovetskii/go-zmanim
* JavaScript - https://github.com/yparitcher/zmanJS
* Kotlin - https://github.com/elfifo4/KosherKotlin / [Maven Central](https://central.sonatype.com/artifact/io.github.elfifo4/kosherkotlin) (an up-to-date fork of [Sternbach-Software's port](https://github.com/Sternbach-Software/KosherKotlin)).
* Monkey C - https://github.com/5E7EN/Garmin-ZmanIQ/tree/rebuild-zmaniq/source/utils/zmanim
* Objective-C - https://github.com/MosheBerman/KosherCocoa
* Python - https://github.com/pinnymz/python-zmanim & https://pypi.org/project/zmanim/
* Ruby - https://github.com/pinnymz/ruby-zmanim
* Rust - https://github.com/YSCohen/rust-zmanim
* Scala - https://github.com/nafg/jewish-date
* SQL - https://github.com/BehindTheMath/zmanim-sql (alpha quality).
* Swift - https://github.com/DanielSmith1239/KosherSwift
* VB6/VBA (Visual Basic) - https://github.com/diaphone1/vbzmanim

ZmanCode Windows App
------------------------
The .NET port was used to create a Windows store app [Zmanim Tray Widget](https://apps.microsoft.com/detail/9pjz9vhm55l7) that is unobtrusive and is readily accessible when needed.

Disclaimer:
-----------
__While I did my best to get accurate results, please double check before relying on these zmanim for <em>halacha lemaaseh</em>__.

------------------------
[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/Elyahu41/KosherSwift?color=eed6af&label=KosherSwift&logo=github)](https://github.com/Elyahu41/KosherSwift/releases/latest)
[![GitHub](https://img.shields.io/github/license/Elyahu41/KosherSwift?color=eed6af&logo=gnu)](https://github.com/Elyahu41/KosherSwift/blob/main/LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/Elyahu41/KosherSwift?logo=github)](https://github.com/Elyahu41/KosherSwift/commits/main)
[![Run unit tests](https://github.com/Elyahu41/KosherSwift/actions/workflows/swift.yml/badge.svg)](https://github.com/Elyahu41/KosherSwift/actions/workflows/swift.yml)
