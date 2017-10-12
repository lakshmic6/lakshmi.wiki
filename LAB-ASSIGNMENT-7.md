**Welcome to LAB Assignment #8 WIKI Page**

**ABSTRACT**

The main objective of this assignment is to provide a plugin to Ionic Frame Work Application created in Lab Assignment 6. The application is located to extract nearby restaurants from a particular location. Now using Google Co-ordinates are implemented by adding the Co-ordinates Cordova Plugin in the Ionic Frame Work Application. Then the application is deployed to the android device. Y-slow is used to test the performance of all the web pages created.

****### Use at least one Cordova Plugin related to the project****

An Ionic Framework Application is created using Brackets Software. A basic login page consisting of Login and Register buttons. On clicking Login, the application is navigated to the main home page. On clicking Register Button,the application opens a register page which takes the details of a new user to login into the page.

A user account is created for ‘Admin’. The username and password are set inbuilt in the application as “Admin”. On clicking Create Account, a new account is created for the new user.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/1.Admin_register.png?raw=true)
 Register page

Entering the correct details/credentials of the user then login will move to home page if else it shows that credentials are wrong pop up message showing that invalid credentials.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/2.Admin_login.png?raw=true)
Login and register page

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/3.Invalid%20Credentials.png?raw=true)
Invalid credentials page.
After successful login into the account, the web page navigates to the Geo location where a button is provided to Get Current Location Co-ordinates.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/4.Co-Ord-page.png?raw=true) Navigating to Geo Location Page from Login Page.

Now the browser asks for the permission to turn on the location services. By allowing location services, the current location coordinates are tracked using the Cordova plugin implemented in the application. Google Maps API track the location address by which location coordinates are displayed on the screen.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/5.Co-ord_location-req.png?raw=true)
Asking permission of the user to know the current location.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/6.Get-Co-Ord.png?raw=true)
 Displaying location co-ordinates  details of the user.

When the user clicks on ‘Get Near By Restaurants’, the application navigates to the list of restaurants nearby sorted according to the nearest distance first. The details of the restaurants like restaurant name and the distance from the current location are also given in the list.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/7.Resto_list.png?raw=true)
List of Near By Restaurants displayed through Web Application.

On selecting a restaurant, further details of the restaurant like Address with postal code, phone number are displayed. Along with these, two options are displayed. ‘View photos’ shows the pictures of the food in the restaurant. By selecting ‘Get Directions’ gets the directions from the current location to the restaurant using Google Maps API.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/8.resto_details.png?raw=true)
 Details of the selected restaurant from the List of nearby restaurants.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/9.resto_images.png?raw=true)
 Displaying photos of food from the restaurant.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/10.Location_maps.png?raw=true)
 Showing the current location in the map.

***### *Use Y Slow to Analyse the Performance of all HTML Pages****

The performance analysis of all HTML pages are done using YSlow Testing Tool. The screenshots are provided below with the grades given to all the HTML pages.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/a.Yslow_test_login.png?raw=true)
  Y Slow analysis for Login Page.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/b.Yslow_test_register.png?raw=true)
 Y Slow analysis for Registration page.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/c.Yslow_test_Co-ord.png?raw=true)
 Y Slow analysis for Geo location page.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/d.Yslow_test_Resto.png?raw=true)
 Y Slow  performance analysis for list of restaurant page.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/e.Yslow_test_Resto_detail.png?raw=true)
 Y Slow Analysis for Restaurant Details Page.

In addition to Yslow, performance analysis is done on the web application through Selenium IDE Tool by running the application in Mozilla Firefox browser.

The screenshot provided below is for the obtained test results.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Test_seleniumIDE.png?raw=true)
 Selenium IDE Testing results for the Ionic Application.

 ****### Deploy application to Android Device****

Mobile Application is created for the Ionic Framework Application. The screenshots given below are the mobile application which is run on an android emulator.

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/1.login.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/2.register.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/3.register_admin.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/4.login_admin.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/5.Login_fail.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/6.geoLoc.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/7.geoLoc_Coord.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/7.Resto_list.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/8.Resto_details.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/8.Resto_pics.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/9.Resto_map.png?raw=true)

![](https://github.com/lakshmic6/lakshmi/blob/master/Lab%20assignment%207/documentation/Mobile/10.resto_map_satellite.png?raw=true)

**REFERENCES**
Google Places

Google Maps

Google Location Co-ordinates Docs

Ionic Frame Work Docs