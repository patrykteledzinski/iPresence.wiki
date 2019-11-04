Welcome to the iPresence technical test for QA

1. The example of manual test cases for https://www.phptravels.net/thhotels/checkout/Ambassador%20Bangkok%20Hotel are storage in excel named Test Cases.xls in project folder.

2. For test automation i use Java + maven + testNG. For run all tests I created testNG file FullRegression.xml. For run it just use cmd in project folder with command "mvn clean test -DtestngFile=FullRegression.xml". If you want to run only one test use for example "Book_Wrong_CardNumber.xml" insted of "FullRegression.xml". I created testNG files for all of tests.
List of tests you can run:

**Book_WithAllData.xml**
**Book_WithExpiredCard.xml**
**Book_Without_BookingInfo.xml**
**Book_Without_Country.xml**
**Book_Without_FirstName.xml**
**Book_Without_LastName.xml**
**Book_Without_PaymentsDetails.xml**
**Book_Without_PhoneNumber.xml**
**Book_Without_SecurityCode.xml**
**Book_WithoutAnyData.xml**
**Book_Wrong_CardNumber.xml**
**Book_Wrong_Email.xml**

3. Regarding to "Pay attention to design patterns and best practices" i used Page Object Pattern and add "iPresence\src\main\java\pageObjects\ExampleHotelPage.java" and "iPresence\src\main\java\pageObjects\LoginPage.java"
I used only one page in tests because I need to test only booking for one hotel.
4. I do not understand why you want to use Selenium Grid when we automate only one browser on one device but i know how to used it to run tests parallel.
5. That page "phptravels.net" works for me vary bad, and when I finished writing tests the new popups start to apears and failing my tests, I hope you will take this into consideration.
6. All time I know how to upgrade that tests framework and always you can add plenty of assertions.

