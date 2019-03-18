![PNR Status App](https://github.com/midhunhk/pnr-status-app/blob/notan/resources/v4/promotional/fg-notan-02.png)
### Introduction
The acronym PNR stands for "Passenger Name Record" and is commonly used in the travel industry. It usually represents a record that contains the itinerary for a passenger, or a group of passengers travelling together.  

This mobile app ("PNRStatusApp") is made with the intention of letting a user check the status of a PNR Number from .booking a ticket with Indian Railways.

### Origins and Need
As a frequent train traveler, I come across situations where I need to check PNR status when I am on my way and on feeble data connectivity. I already had a desktop version of this application developed on Adobe AIR platform. But I felt it would be more useful if it could be used while travelling, as logging into a website, entering the details and waiting for the result to load takes time.

### Version 2
I already had developed an Adobe Flex based desktop application for keeping track of PNR Numbers and their status. However it was not a practical application when you travel. So I worked on a basic version as an Android app, when the latest version was Gingerbread at the time. This was a great personal project to learn Android App Development.

### Version 3
PNRStatusApp 2.0 was a simple app that had many limitations. I did a complete rewrite of the app around 2013 focusing on Holo design guidelines that became PNRStatusApp 3.0.

### Version 4
In order to comply with the latest Google Play policies, mainly the following ones a Version 4.0 update was done in March .
 - Target Android API 28
 - Remove `SMS_READ` permission usage  

To achieve this, the project had to be first upgraded to the Gradle based Android Studio version from the legacy Eclipse project. Along with the upgrade, the app was given a fresh coat of paint and now follows Material Design principles.

### Future
The architecture used by the app is outdated and difficult to maintain. There are plans to re-architect the app as well as converting to Kotlin in the future.