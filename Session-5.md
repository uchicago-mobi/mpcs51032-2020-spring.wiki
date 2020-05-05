> There were significant improvements made to Core Data and watchOS6 in iOS 13.  If you are consulting online
> resources, make sure that they are current.

Core Data
---------

* Apple Core Data
  - [Core Data Framework Guide](https://developer.apple.com/documentation/coredata)
  - [Core Data Programming Guide](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CoreData/cdProgrammingGuide.html)
  - [Core Data Batch Programming Guide](https://developer.apple.com/library/prerelease/content/featuredarticles/CoreData_Batch_Guide/Introduction/Introduction.html)

* WWDC Videos
  * [What's New in Core Data - WWDC 2016](https://developer.apple.com/videos/play/wwdc2016/242/)
  * [What's New in Core Data - WWDC 2017](https://developer.apple.com/videos/play/wwdc2017/210/)

* Beginning Core Data
  - [Core Data Tutorial: Getting Started - Ray Wenderlich](http://www.raywenderlich.com/85578/first-core-data-app-using-swift)
  - [Core Data Stack in Swift](https://www.andrewcbancroft.com/2017/05/15/a-swift-implementation-of-the-core-data-stack-using-nspersistentcontainer/)
  - [Core Data Cheat Sheet for Swift iOS Developers - Andrew Bancroft](https://www.andrewcbancroft.com/2015/02/18/core-data-cheat-sheet-for-swift-ios-developers/)
  - [Sharing a Core Data Model with a Swift Framework - Andrew Bancroft](https://www.andrewcbancroft.com/2015/08/25/sharing-a-core-data-model-with-a-swift-framework/)

* Advanced Core Data
  - [Objc.io #4](http://www.objc.io/issue-4/) - Core Data
  * [Lightweight Migrations in Core Data Tutorial](https://www.raywenderlich.com/174025/lightweight-migrations-in-core-data-tutorial)
  * [Multiple Managed Object Contexts with Core Data Tutorial](https://www.raywenderlich.com/174082/multiple-managed-object-contexts-with-core-data-tutorial)
  - [Using Swift to Seed a Core Data Database - Andrew Bancroft](https://www.andrewcbancroft.com/2015/02/25/using-swift-to-seed-a-core-data-database/)

Apple Watch
-----------
* Official Apple Documentation
  - [Apple’s official WatchKit page](https://developer.apple.com/watchkit/)
  * [App Programming Guide for watchOS: Developing for Apple Watch](https://developer.apple.com/library/watchos/documentation/General/Conceptual/WatchKitProgrammingGuide/index.html#//apple_ref/doc/uid/TP40014969-CH8-SW1)
  - [Apple Watch Human Interface Guidelines](https://developer.apple.com/library/prerelease/ios/documentation/UserExperience/Conceptual/WatchHumanInterfaceGuidelines/Notifications.html#//apple_ref/doc/uid/TP40014992-CH20-SW1)

* WWDC 2019
- https://developer.apple.com/documentation/watchkit/building_watchos_app_interfaces_with_swiftui
- Building Independent Watch Apps: https://developer.apple.com/videos/play/wwdc2019/208

* Apple Watch Videos from WWDC 2015 (most of this information is outdated). I list them here for reference only.
    - https://developer.apple.com/videos/play/wwdc2015/105/
    - https://developer.apple.com/videos/play/wwdc2015/207/
    - https://developer.apple.com/videos/play/wwdc2015/802/
    - https://developer.apple.com/videos/play/wwdc2015/208/
    - [WatchKit Trips and Tricks](https://developer.apple.com/videos/play/wwdc2015/228/)

* WWDC 2016
    - [What's New in watchOS 3](https://developer.apple.com/videos/play/wwdc2016/208/)
    - [Architecting for Performance on watchOS 3](https://developer.apple.com/videos/play/wwdc2016/227/)  
    - [Building Great Workout Apps](https://developer.apple.com/videos/play/wwdc2016/235/)
    - [Keeping Your Watch App Up to Date](https://developer.apple.com/videos/play/wwdc2016/218/)
    - [Quick Interaction Techniques for watchOS](https://developer.apple.com/videos/play/wwdc2016/211/)


* Other tutorials from around the Internet
    * [As I Learn WatchKit](https://david-smith.org/watchkit/) - This is a series that has quite a bit of good information and tutorials on things to think about when developing for watchOS.  There is some information here that is outdated because of watchOS 2, so pay attnetion to `openParentApplication:reply:`.  This is a giveaway for older API.
    - [“Hello World” WatchKit Tutorial](http://natashatherobot.com/hello-world-watchkit-app/)
    - [ClockKit Deep Dive: Text Providers (ClockKit #2)](http://kristina.io/clockkit-deep-dive-text-providers-clockkit-2/)
    - [watchOS 2 Tutorial: Transferring images using tran](http://kristina.io/watchos-2-tutorial-transferring-images-using-transferfile-watch-connectivity-3/)
    - [watchOS 2 Tutorial: Using application context to t](http://kristina.io/watchos-2-tutorial-using-application-context-to-transfer-data-watch-connectivity-2/)
    - [WatchOS 2 Tutorial: Animations Using Groups](http://kristina.io/watchos-2-tutorial-animations-using-groups/)
    - [watchOS 2 Tutorial: Using sendMessage for Instanta](http://kristina.io/watchos-2-tutorial-using-sendmessage-for-instantaneous-data-transfer-watch-connectivity-1/)
    - [watchOS 2: How to communicate between devices using Watch Connectivity](http://kristina.io/watchos-2-how-to-communicate-between-devices-using-watch-connectivity/)  
    - [WatchKit: Hierarchical Navigation](https://www.natashatherobot.com/watchkit-hierarchical-navigation/#)
    - [Page-Based Navigation](http://natashatherobot.com/watchkit-page-based-navigation/)
    - [Let’s Create a Table](http://natashatherobot.com/watchkit-create-table/)
    - [WatchKit: Actionable Notifications](https://www.natashatherobot.com/watchkit-actionable-notifications/#)

* User Notifications (for iOS and watchOS)
  - [iOS 10: Creating Custom Notification Interfaces](https://code.tutsplus.com/tutorials/ios-10-creating-custom-notification-interfaces--cms-27251)
  - [iOS 10: Creating Custom Notification Interfaces](https://code.tutsplus.com/tutorials/ios-10-creating-custom-notification-interfaces--cms-27251#)


* SwiftUI
- Building Your First App: https://developer.apple.com/videos/play/wwdc2019/204

Assignment
----------
Assignment 3 is split in two parts to first allow us to learn about and implement some new frameworks during this week and then apply everything we've done to build a new application next week. The application we eventually will be building is a cross-platform Quiz application.

The new key technologies we will be using this week are Core Data and watchOS...but we will be using many of the frameworks we have used in previous applications (including SwiftUI). The biggest challenge in working with Apple Watch is to manage data on the device, whether you are sharing data with a companion iOS application, using `CloudKit` or making network calls directly with `URLSession`.  We will focus on these in next weeks class.  

In the meantime, please complete the following tutorials so that you are comfortable with working with `CoreData` and simple `watchOS` functionality.  _Note that there are some additional features to implement that I am asking you to implement._

## Tutorial 1
* [Getting Started with Core Data Tutorial](https://www.raywenderlich.com/173972/getting-started-with-core-data-tutorial-2).  The first video of the video series is available free [here](https://videos.raywenderlich.com/courses/98-beginning-core-data/lessons/1)
  - In addition to the tutorial, add a `UISearchController` that provides live searching of the data store.  See the slides and playground for examples.

## Tutorial 2
* Follow this tutorial series on developing a watchOS Application. Please note that you do build a companion iOS app, but you will notice that it doesn't do anything. This is the pre watchOS 6 style of building applications, however, it is the most popular way of delivering iOS application today, so it is important to learn. It also uses `WatchKit` for the UI, where as we will focus on using SwiftUI for our application.

  * [watchOS 4 Tutorial Part 1: Getting Started](https://www.raywenderlich.com/170177/watchos-4-tutorial-part-1-getting-started)
  * [watchOS 4 Tutorial Part 2: Tables](https://www.raywenderlich.com/170193/watchos-4-tutorial-part-2-tables)
  * [watchOS 4 Tutorial Part 3: Animation](https://www.raywenderlich.com/170203/watchos-4-tutorial-part-3-animation)
  - In addition, add weather alert information on the details on the home screen that indicates if there is an active weather alert for the airport. Use a symbol (image or emjoi) to indicate if there is an alert active or not. Use the API provided by the National Weather Service (https://www.weather.gov/documentation/services-web-api). Use `URLSession` to download the alert data.

## Tutorial 3
* Finally, please follow Apple's Landmarks Tutorial (https://developer.apple.com/tutorials/swiftui/tutorials). This tutorial highlights all the best features of developing for Apple's platforms by making a cross platform (iOS, Watch and Mac) application. We will use many of the features implemented to make our Quiz application next week.


### Due Date ####
Please complete all three tutorials by May 12, 2020 at 5:29pm. Use the assignment repos to submit your assignments.
