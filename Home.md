![PNR Status App](https://github.com/midhunhk/pnr-status-app/blob/notan/resources/v4/promotional/fg-notan-02.png)
### Introduction
The acronym PNR stands for "Passenger Name Record" and is commonly used in the travel industry. It usually represents a record that contains the itinerary for a passenger, or a group of passengers travelling together.  

This mobile app ("PNRStatusApp") is made with the intention of letting a user check the status of a PNR Number from .booking a ticket with Indian Railways.

### Origin
As a frequent train traveler, I come across situations where I need to check PNR status when I am on my way and on feeble data connectivity. I already had a desktop version of this application developed on Adobe AIR platform. But I felt it would be more useful if it could be used while travelling, as logging into a website, entering the details and waiting for the result to load takes time.

### Version 3
It was at this time that I was learning Android app development and decided to write an app to solve this problem. An initial attempt resulted in a basic PNRStatusApp 2.0 release which was limited in many ways. A rewrite was done focusing on Holo design guidelines that became PNRStatusApp 3.0.

### Version 4
In order to comply with the latest Google Play polcies, mainly the following ones a Version 4.0 update was done in March .
 - Target Android API 28
 - Remove `SMS_READ` permission usage  

To achieve this, the project had to be first upgraded to the Gradle based Android Studio version from the legacy Eclipse project. Along with the upgrade, the app was given a fresh coat of paint and now follows Material Design principles.