Chapter 3

Requirements

3.1  Functional Requirements [User Story]

1.As a new user I want to register my account So that, I can get benefited by this app.

•Confirmation/Acceptance:
–Open the application or website
–Click onRegistration
–Enter all the information
–Click onRegister

(a)Success–
-“Remember me” ticked – store cookie/automatic login next time.
–“Remember me” not ticked – force login next time.

(b)Failure
–Email not match with regex, show error: Please provide a valid email
–Password is less than 6 digits, show error: Password must include at least 6 digits time.
–Any field left blank, show error: All the fields must be filled up
–User type not selected, default type will be buyer.


2.As a registered user I want to change my password So that,I can keep my account secure.
•Confirmation/Acceptance:
–Open the profile tab
–Click on Setting
–Click on ChangePassword
–Enter the new password
–Enter the old password
–Click on Save

(a)Success
•“Congratulations!your password has been changed. Thanks!” - pop up will show.

(b)Failure
•Old password may not match with the given password [now], show error: Please provide your old password correctly.
•New password is less than 6 digits, show error: Password must include at least 6 digits time.
•Any field left blank, show error: All the fields must be filled up



3.As an ancient user I want to set privacy on my essential personal information So that,I can keep my personal information secure.

•Confirmation/Acceptance:
–Open the profile tab
–Click onSetting
–Choose the information you want to hide
–Click onPrivacy
–Set privacy as only me
–Click on Save

(a)Success
•Change has been successful - pop up will show.

(b)Failure
•Some fields can’t be hide, show error: You can’t hide this information. Please select another one.
•Any field left blank, show error: All the fields must be filled up




4.As a user I want to get a receipt of money transaction So that,I can insure that the payment process is reliable and protected.

•Confirmation/Acceptance:
–Open the PayNow option
–Click onBkash
–Enter your Bkash ID
–Enter the amount
–Enter your password
–Press and hold onSend money
–Transaction receipt will be shown

(a)Success
•Money transaction has been successful - pop up will show.
–A receipt will show with a option if the user wants to print it or not.

(b)Failure
•Invalid Bkash ID / password, show error: Please check your Bkash ID/password again.
•Internet connection lost, show error: Please check your internet connection.
•Any field left blank, show error: All the fields must be filled up.





3.1.1  Tenant perspective


1.As a user I want to search for house So that,I can easily find my favorite house with location.

*Small Sub User Story:As a registered tenant I want to be recommended houses So that, I can easilyfind my intended house with my given location.

•Confirmation/Acceptance:
–Open the home page
–Click onTenant–Enter the location in the search option–Click onSearch

(a)Success
•Results will be shown via list view in the portal.

(b)Failure
•Invalid location, show error: Please enter the location again.
•Search field left blank, show error: The field must be filled up.



2.As a user as tenant I want to see the houses in AR view So that,I can see the product in real time with the camera of the mobile app.

•Confirmation/Acceptance:
–Open the tenant page–Open the house view details page
–Click on ARview
–Exit from the view

(a)Success
•House will be shown as AR view.

(b)Failure
•Not enough light, show error: The environment doesn’t have enough light to find a surface.Please wait till environment changes, before showing the product.
•Internet connection lost, show error: Please check your internet connection.




3.As a user as tenant I want to get the details of the house So that,I can get some idea about that house.

•Confirmation/Acceptance:
–Select the house–Click on ViewDetails

(a)Success
•Detailed information of that house will be shown.

(b)Failure
•House details not downloaded in time limit of 30 seconds, show error: Couldn’t connect to server, please check your internet connection and try again later. Appear Retry button.




4.As a user i want to discuss with other people which location is good for living So that,I can get nearer hospital facilities and can educate my children by admitting into good school.

•Confirmation/Acceptance:
–Open the home page
–Enter the location
–Click on Search

(a)Success:
•Result will be shown

(a)Failure:
•Invalid address, show error: Couldn’t connect to server, please check your internet connection and try again later.



5.As a user as a tenant i want to decorate my home So that,my house looks good and organised.

•Confirmation/Acceptance:
–Open the house details page
–Click on Decorate

(a)Success:
•Result will be shown
(a)Failure:
•Weak internet, show error: please check your internet connection and try again later.



6.As a user as a satisfied tenant i want to rate this app So that,others can know more about this and get their desire home.

•Confirmation/Acceptance:
–Open the demo page
–Click on Rate
–Click on Enter

(a)Success:
•Rating is completed

(a)Failure:
•Invalid source, show error: Please log in first.




7.As a user as tenant I want to convert dollar into tk So that,I can see how much i have to pay.

•Confirmation/Acceptance:
–Open the tenant page
–Enter the rent in dollar
–Click on Convert
–Exit

(a)Success:
•Converted Successfully

(a)Failure:
•Could not convert, show error: Please choose the proper currency.



8.As a user as tenant I want to get a membership card So that,I can get all the privileges.

•Confirmation/Acceptance:
–Open the login page
–Click on Membership
–Exit

(a)Success:
•Successfully become a member

(a)Failure:
•Invalid source, show error: Please try again.





9.As a user i want to see a flat which is faced in south So that,I can get proper sun light and fresh air.

•Confirmation/Acceptance:
–Open the home page
–Enter the location
–Click on Search
–exit

(a)Success:
•Result will be shown

(a)Failure:
•Invalid address, show error: The house you are looking are not available in this region please enter the address again.







3.1.2  Landlord perspective

1.As a user as landlord i want to send reminders to tenants about upcoming payments and due date So that,it can automatically calculate and charge late fees and notify the tenant of late/missed payments.

•Confirmation/Acceptance:
–Open the reminder page
–Click on Reminder
–exit

(a)Success
•Successfully send alert message.

(b)Failure
•Weak internet connection, show error: Please check your internet connection and try again.



2.As a user as landlord i want to show some new flats which is in minimum range So that,any family can afford it.

•Confirmation/Acceptance:
–Open the tenant page
–Enter the range
–Click on Search
–exit

(a)Success
•Result will be shown.

(b)Failure
•Invalid range, show error: Please try again.


3.As a user as a landlord I want to verify some information of tenants So that,I can prevent my land from crime and ensure the security.

•Confirmation/Acceptance:
–Open the interested requested from tenant
–Click on Confirm or Decline
–exit

(a)Success
•Successfully verified.

(b)Failure
•Invalid result, show error: Could not verified and Please try again.



4.As a user as a landlord i want to give my land to any married couple or a family So that, strangers can not access my land unnecessarily.

•Confirmation/Acceptance:
–Open the interested requested from tenant
–If the tenant type matched Click on Confirm else Decline
–exit

(a)Success
•Command successful.

(b)Failure
•Not successful, show error: Please try again.






3.1.3  Admin perspective

1.As an admin I want to view the admin dashboard So that, I can update some records if necessary.

•Confirmation/Acceptance:
–Change order status
–View order details
–Check for any complain
–Click on Save
–Exit that page

(a)Success
•Updated successfully.

(b)Failure
•No order to view.


2.As an admin I want to view the category menu So that, I can add new, remove or edit existing categories if necessary.

•Confirmation/Acceptance:
–Create a new category
–Edit existing category
–Remove existing category
–Click on Save
–Exit that page

(a)Success
•Updated successfully.

(b)Failure
•No category to edit/delete
•Category Limit reached, no more category can be added.


3.As an admin I want to view the product menu So that,I can add new, remove or edit existing products if needed.

•Confirmation/Acceptance:
–Create a new Product
–Edit existing Product
–Remove existing Product
–Add product description
–Add 2D images of the product
–Click on Save–Exit that page

(a)Success
•Updated successfully.

(b)Failure
•No product to edit/delete
•Product capacity reached: no more products can be added!
•Invalid file uploaded for 2D image: Please upload a valid file!
•File size too big: File is too large to upload






Non Functional Requirements

Performance Requirements
The requirements in this section provide a detailed specification of the user interaction with the software and measurements placed on the system performance.
 
Prominent search feature}

TITLE: Prominent search feature

OVERVIEW: The search feature should be prominent and easy to find for the user.

PURPOSE: In order to for a user to find the search feature easily.


Usage of the search feature

TITLE: Usage of the search feature

OVERVIEW: The different search options should be evident, simple and easy to understand.

PURPOSE: In order to for a user to perform a search easily.


Usage of the result in the list view
TITLE: Usage of the result in the list view

OVERVIEW: The results displayed in the list view should be user friendly and easy to understand. Selecting an element in the result list should only take one click.

PURPOSE: In order to for a user to use the list view easily.


The reliable accuracy of the information
TITTLE: The reliable accuracy of the information

OVERVIEW: All of the provided information by the system must be accurate, reliable and trustworthy to the users. 

PURPOSE: In order to for a user to have faith in our system and get accurate information.


Response time
TAG: Response Time

GIST: The fastness of the search

SCALE: The response time of a search

METER: Measurements obtained from 1000 searches during testing.

MUST: No more than 2 seconds 100 perecnt of the time.

WISH: No more than 1 second 100 percent of the time.


System dependability
TAG: System Dependability

GIST: The fault tolerance of the system.

SCALE: If the system loses the connection to the Internet, the user should be informed.

METER: Measurements obtained from 1000 hours of usage during testing.

MUST: 100 percent of the time. 



Safety Requirements
To ensure no data is lost in case the user decides to change devices or if the user's device is extensively damaged all data will be stored in cloud storages. This will allow safe storage and easy accessibility from anywhere.

Security Requirements
The System shall not disclose any personal information about the users. The Application shall not grant access to an unauthorized user and the Application shall not communicate with any other devices or servers while in use by the user.

Software Quality Attributes
The requirements in this section specify the required reliability, availability, and maintainability of the software system.

Business Rules
The system will have two different editions based on the business models.

Freemium : 
This version of the app which will be available for the general masses will contain all the basic features described above. This specific version will also contain advertisement in forms of banners or short video clips. User will be able to remove advertisement buy purchasing the add free subscription which will be offered after successful registration to the app.

Enterprise edition:
This version will be designed specifically for small or large scale businesses and will be subscription based. In addition to the basic features the version will provide extra features such as multiple user access, finance analytics etc.

Appendices

Appendix A
Glossary
API: Application Protocol Interface. This is the part of a program that lets other programs or services interact with the data in the former and viceversa.

Framework: It is like the base of a program that provides generic functionality but can be custom built for specific purposes.

Backend: The part of an app service that works behind the scenes away from the user's device, usually in the cloud (server computer owned by the company)

Proprietary: Owned by that particular company/person etc.

Analysis Models
We plan to include class diagrams after the prototype is finished.




