The program was designed to consist of a basic component and three distinct components built on the basic one.

**The basic component** is the first created and consists of **domain + general** packages. Thus, here are the entities used in the application on the basis of which the program obtains its functionality.

The other three components are the component that connects to the database _**(lib folder + domain package + repository package)**_, the component that represents the interface _**(view package)**_, and the intermediate component _**(services package)**_ that connects the two previously mentioned. These components have been developed independently of each other so that subsequent modifications are as simple and efficient as possible. For example, if you change the storage mode, only the repository classes should be changed, and if you change the GUI, only the view components should be changed.

We can distinguish 6 packages:

# **1. Domain**

This package contains the entities (objects) used in the program. These are Ticket, the three types of events, Client, Organizer, Address, and Location.

# **2. General**

It contains the interfaces used, the abstract event class, and the two comparators (one for price and one for date). These comparators are used when sorting in the GUI interface.

# **3. Connection**

It contains only the class that deals with connecting to the database and sending queries to it. In this class, you can change or add other credentials for the connection to the database and you can also intervene in the way queries are made in it. The _**DatabaseConnection**_ class works with the driver for the _**MySQL connector**_ (located in the _lib_ folder) to be able to connect to the _MySQL_ database.

For this program, we chose to use a _MySQL database_ which we chose to operate from the _phpMyAdmin_ interface using _XAMPP_. The structure of the database consists of 7 tables:
- addresses
- clients
- organizers
- tickets
- cultural_events
- music_events
- sport_events

We chose to use a separate table for addresses because the address object is included in all other tables and so if there is a change in the address class (inserting a new field or deleting another) we should make changes only in the address table.

There are independent tables for events because we considered that each can have independent attributes applying the same reason as the address table. Also, adding a new type of event to the database would be relatively easy because only a new table would be needed. Of course, changes in the structure of the program would be necessary, but here we are only referring to the introduction in the database.

# **4. Repository**

It contains the classes that deal with database transactions. Together with the connection package, this package forms the component that connects to the database. Each class (without Location because it was not necessary) has its own repository. Also, the three types of events have a single repository class. The repository classes implement the _**DatabaseManipulation <T>**_ interface to keep the basic functions required for each object and also each of them contains independent functions according to the need of each type of object. For example, clients and organizers have _login_ functions and _exist_ to log in or to check if there is already an account associated with certain credentials.

These functions in the repository classes are called only in the service classes of each object. Also, the instances of these classes exist only in the service classes. So no other component of the program communicates directly with the repository.

# **5. Services**

It contains the classes that represent the intermediate component, ie the component that makes the connection between the view part and the data storage/retrieval part of the database. There is a service class for each repository class plus an audit class _**(AuditService)**_ and the main one called _**CompanyService**_.
Each service class that has its correspondence in the repository implements exactly the same functions in the repository, calling those in that class. Thus, these are only intermediate classes, being used in the program to reach the repository ones.

_**AuditService**_ has the role of logging certain messages in a file _(logs.csv)_ depending on the actions in the program, such as creating a client account, adding an event, etc.

_**CompanyService**_ is the main class of this program. It contains instances of all service classes plus two variables that contain the login sessions, one for the client and one for the organizer. The instance of this class is created in the _main function_ when the program is run and is transmitted as a parameter to the main GUI form to facilitate the actions within it. Thus, any action on the part of the GUI will pass through the _CompanyService_, which will request actions from the services, following which they will request actions from the repository and subsequently reaching the database.

# **6. View**

It contains the forms that make up the GUI part of the application. Practically everything related to the graphical interface can be found in this package (both the form created with the IDEA tool and the classes that contain the source code). By forms, we refer to the window that appears.

There are 4 forms:

## **6.1. MainForm**

Which is the main window that opens when the program runs. All inputs in this form that request data entry contain a place-holder that is deactivated when the box is clicked. If no placeholder value is entered, the placeholder will be replaced. This type of placeholder works by creating focus listeners. So when you reach with the mouse and click, the component receives the focus and thus the place-holder is deactivated. When the focus is lost, it is activated only if nothing has been entered.
Depending on the actions performed in the program, the main window has 3 modes.


### **6.1.1. Visitor mode**
#### **6.1.1.1. Login as Client / Login as Organizer**

These buttons use a simple mechanism. The person who wants to log in enters the credentials and presses one of the two login buttons depending on the account they want to log in to. These are connected, via the _CompanyService_ instance, to the _login _and _exist _functions of the _ClientService/OrganizerService_ service classes. As previously specified, these classes will link to the repository classes that will perform the necessary transactions to verify that logging can be done. If it can be done then _CompanyService_ will update its client or organizer instance and switch to login mode. The login method involves hiding and displaying certain fields for the client or organizer. This is done by setting the visibility to _false/true_ when the login is successful. If the login is not successful, an information message will be displayed near the credential entry area so that the process can be resumed or a new account created.

#### **6.1.1.2. New client account / New organizer account**

You can create a new account for the _organizer/client_ by pressing one of these two buttons. When you click, a new form will open, namely the _**UpdateAccountForm**_ form. Its detail will be realized in a later subpoint but it is worth mentioning that when it opens the access to the main window _MainForm_ will be restricted. Thus, until the current account creation window is closed, it will be the only one in which actions can be performed. This is done by setting the set to enable attribute to false for the window from which the call was made, making it temporarily inaccessible.

####  **6.1.1.3. Search Event Box**

It works independently of the rest of the filters and does not react when the _Show Events_ button is pressed. It is operated as data is entered into it, there is a _key listener_ that searches as characters are typed in the search box. The search for each value is done in the database, so what is displayed at a certain time in the main event display panel does not matter. Thus, the mode of operation is as follows:
- Extract the value from the search box
- All events are extracted from the database
- It is checked for each event if the searched value is found in the event data. This is done by transforming the event data into a string, in which the previous search will be performed. If the value is found the event is selected for the final display step, otherwise it is ignored
- All selected events are displayed

#### **6.1.1.4. Show Events**

As I have in step **6.1.1.3** the filter area works independently of the search area. However, here too the filtering will be done based on all the events in the database. The way it works is the following:
- check which types of events are checked and are extracted from the database (if there are none checked, all are considered)
- if there are data in the organizer field and the city field, check which of the previously taken events do not contain these values ​​and delete them (if both are entered, they must contain both)
- check that they exceed the price selected at the _price_ if it is > 0 (for values ​​<= 0 the value in the _price_ box is not taken into account).
- check if the sort boxes are checked. If none is checked the result is displayed, if both are checked the price is sorted and then after the date otherwise only the selected sort is done. Sorting is done by calling the _EventComparatorByPrice_ and _EventComparatorByDate_ comparators in the general package.
- the events that fulfilled the previous conditions are displayed in the order obtained after the sortings (if necessary).


#### **6.1.1.5. Reset Filters**

Reset all filters by setting the _checkboxes_ to false (unchecked), the price to 0, and for the organizer and city, the default place-holder is set.

####  **6.1.1.6. Event display area**

It consists of a _JPanel_ component in which a _JList_ component has been inserted. The JList component works on the basis of a model, this model actually representing a string vector. Thus each row in this list is actually a string generated with the _presentationPrint()_ function existing in the _Event_ abstract class and the extended classes in it.

This component will display all the events in the database (at the initial loading of the program), all the events that correspond to the value in the search box (later, if necessary), or all the events that correspond to the selected filters (later, if necessary ).

Because each row is a string, it is understood that it is difficult to identify the event. So the solution we chose was to add at the beginning of each row an _**EventId**_ marker: _**x # y #**_ which has an important role because of the integer numeric data **x** and **y** help to identify the event in the database. **Y** represents the table of the type of event (1 for musical events, 2 for sports, and 3 for cultural ones), and **x** represents the id of the event in the respective table. Thus, in order to identify an event, a split string is made after the **#** character in order to obtain the two values ​​**x** and **y**, after which the event is identified in the database. This identification is necessary when selecting an event using the mouse (by clicking) or the arrows on the keyboard.

The mode of operation is as follows:
- Select the desired event. Use the mouse click or the arrow keys on the keyboard. The _JList_ component thus has two listeners, one for the mouse and one for the key, and when one of the two is triggered, the selected string will be taken over (the facility offered by the _JList_ component by taking over the indexes of the selected strings). If several events are selected at the same time (possible feature), only the first selected event will be retrieved.
- the event will be identified in the database by splitting by the character **#** and will be identified according to the **x** and **y** values ​​mentioned above
- the details about the selected event will be set in the detailed display panel

Also, as a small observation, when an event has the number of tickets available = 0 so it is a SOLD OUT event, it will be colored red using the _setCellRender_ attribute of the _JList_ component.

#### **6.1.1.7. The detailed event display panel**

All fields are labels, those on the first column being fixed while those on the second column are set when an event is selected according to the previous point. The way the data is displayed is the following:
- Select the event using the mouse or arrow on the keyboard and identify the event according to point 6.1.1.6
- Extract the data of the basic event and set the labels accordingly
- The type of event is identified
- Depending on the type of event, certain specific labels will be displayed as follows:
                 _**Music**_: genre/training
                 _**Sport**_: Home / Guest /
                 _**Cultural**_: Cultural type / Guests
   and using the _setVisible_ attribute with _true/false_ values ​​as needed.
- a specific picture representing the type of event is set.

Also, as an observation, when no event is selected, no value will be displayed in the second column.

### **6.1.2. Client mode**

Switching to client mode is done only from visitor mode, entering valid data for login. When logging in immediately, ie when clicking on the _Login as Client_ button, after successfully passing the credential verification step, the _Login as Client / Login as Organizer / New client account / New organizer account_ buttons will be hidden. the visibility of the components is false and the _Buy Ticket / View Tickets / Update Account / Logout_ buttons will be displayed, setting the visibility of the components to true. It is also very important that the client session from _CompanyService_ will be set, the client is the one identified in the database by the credentials entered.

#### **6.1.2.1. Buy Ticket**

When this button is pressed, the following happens:
- it will be checked if there is only one selected event in the event display area. This is done by taking all the indices of the selected events in a vector, a feature that exists as an attribute of the JList component. Thus if the length of the vector will be different from 1 an error message will be displayed.
- if only one event will be selected, it will move to the stage of checking the available seats on the selected event. Thus if this is SOLD OUT also an error message will be displayed.
- if more seats are available, the ticket object will be created
- the ticket type object created previously will be linked to the selected event and to the session client
- the object will be added to the database and the message Sold Ticket + ticketIdentifier will be logged in using AuditService
- a confirmation message will be displayed informing the customer that the ticket has been purchased

#### **6.1.2.2. View Tickets**
W
hen clicking, a new form will open, namely the TicketsForm form. Its detail will be realized at a later subpoint but it is worth mentioning that when this form opens the behavior will be exactly the one from 6.1.1.2. regarding the access of the main window.

#### **6.1.2.3. Update Account**

Update Account offers the same functionality as the New client account button described in subsection 6.1.1.2. This will open the same UpdateAccountForm form, the access behavior to the main window being the same. The major difference is that when opening this form its fields will be filled in using the session client data. Thus while at 6.1.1.2. the form has empty fields here will already be filled in. Also, the username field cannot be changed, because it was wanted for each client to have a unique username for an easier identification in the database. The way to fill in the fields is to extract the data from the session client and set the values ​​for the existing components in this form.

#### **6.1.2.4. Logout**

Logout has a simplistic functionality and involves resetting the session client to null (so no one is logged in) and returning to visitor mode, so performing the reverse steps from logging into client mode to show / hide certain fields.

#### **6.1.2.5. Event display area**

As in 6.1.1.6.

#### **6.1.2.6. Detailed event display panel**

As in 6.1.1.7.

### **6.1.3. Organizer Mode**

Switching to the organizer mode is done only from the visitor mode, entering valid data for login. At the time of login, ie when clicking on the Login as Organizer button, after successfully passing the credentials step will hide the Login as Client / Login as Organizer / New client account / New organizer account / Remain filters, sort checkboxes, organizer, city, and price filters setting component visibility to false and View Sold Tickets / Update Account buttons will be displayed / Logout / Update Event / Add Event / Remove Events setting component visibility to true. It is also very important that the organizer session from CompanyService will be set, the organizer is the one identified in the database by the credentials entered.

#### **6.1.3.1. View Sold Tickets**

The action of launching the TicketsForm form takes place as in 6.1.2.2. The differences in display and internal functionality are detailed in the sub-item 6.3 TicketsForm.

#### **6.1.3.2. Update Account**

As in 6.1.2.3 with the specification that now there is no session client but a session organizer.

#### **6.1.3.3. Logout**

As in 6.1.2.4. with the specification that now there is no session client but a session organizer.

#### **6.1.3.4. Add Event**

When you click, a new form will open, namely the AddEventForm form. Its detailing is done in sub point 6.4. AddEventForm and it is worth mentioning that when this form opens the behavior will be exactly the one from 6.1.1.2. regarding the access to the main window.

#### **6.1.3.5. Update Event**

At the moment of pressing, a check will be made in the style of the one from 6.1.2.1. so that there is only one event selected. The part with the number of available tickets will not be considered. After an event is selected, a new form will open as in 6.1.3.4. with the specification that now the fields will already be completed with the event selected in the style from point 6.1.2.3.

#### **6.1.3.6. Remove Events**

When the button is pressed, it is checked if there is an event selected, otherwise an error will be displayed. If at least one selected event exists then the next step will be to delete the selected events as follows:
- The event is identified in the database by splitting after # as in point 6.1.1.6
- Extract the event address id from the address table
- The event is deleted
- The event address is deleted
- The process is resumed for the remaining selected events if any
- The remaining events for the session organizer are displayed

#### **6.1.3.7. Event display area**

As in 6.1.1.6 with the important specification that now not all the events in the database are displayed but only the events of the session organizer.

#### **6.1.3.8. The detailed event display panel**

As in 6.1.1.7.

## **6.2. UpdateAccountForm**

Represents the window that opens when one of the buttons New Client Account / New Organizer Account / Update Account is pressed. When the main window opens, the MainForm will no longer be active and only actions can be performed in the UpdateAccountForm window. It has three modes.

### **6.2.1. Visitor mode**

This is represented by a window with blank fields that opens when you click on the New Client Account / New Organizer Account buttons. Its name is Create Client Account / Create Organizer Account and contains the Create client account / Create organizer Account button. In this way, the purpose of this window is to allow the entry of data for the creation of a new client/organizer account. The difference between the call using the New Client Account vs New Organizer Account button is that the first one will create a client account and that two extra fields will be displayed (age and gender), while the second one will allow the creation of an organizer account not displaying the age and gender fields. This display/hiding of the fields is done by setting their visibility to true/false.

#### **6.2.1.1. Create Client Account**

When you press this button, you will start checking all the existing fields in this window. The purpose is to check if there are blank fields if the age is in the expected range (the expected range is 14-150) and if gender is selected. For this purpose, the checkFields function is used, which checks these fields. Thus for the corresponding components for taking over the data for username, password, name, city, country, street, phone it is checked if something is entered while for the age it is checked if the age is between 14 and 150, and for gender, it is checked if it is selected, male or female. At the end of the evaluation, all the labels of the components that do not meet the conditions will be set in red to highlight that there is an error.

Thus the steps executed after pressing the button are
- Field check
- Setting errors if necessary
- If there were no errors, the data from the fields are taken in internal variables
- Create an address object using data from city, country, street, and phone.
- This address object is inserted in the database and its primary key address_id is obtained
- A client type object is created using the data from the rest of the fields and the id of the previously inserted address which in the case of the client table represents a foreign key.
- The client is added to the database
- An Added Client + username log message is displayed using the audit class
- Close the window and return control of the main window.

#### **6.2.1.2. Create Organizer Account**

Execute the same steps as in 6.2.1.1. with the difference that here the field of age and gender no longer exists and that instead of a client object an object of the organizer type will be created.

### **6.2.2. Client mode**

When a customer is logged in, if they click on Update Account, the UpdateAccountForm form will open. The initial difference from the visitor mode is that the window name will be Update Client Account and that all fields will be filled in by taking the session client data and setting the fields with those values.
In the next step, you can enter new values ​​in each field (you can delete or add). When it is considered that everything is correct, click the Update Account button which, when checking the fields, works as the New Client Account button described in subsection 6.1.1.2. In the second stage, after the fields are valid, new objects such as address and the client will not be created as in 6.2.1.1, but the existing ones will be updated, after which they will be updated in the database using the update function from the repository of each Also the log message will be changed this being Update Client + name.

### **6.2.3. Organizer Module**

As in the client mode described in 6.2.2 with the specification that here everything will relate to the organizing object instead of the client object and that the elements age and gender no longer exist.


## **6.3. TicketsForm**

Represents the window that opens when one of the View Tickets / View Sold Tickets buttons is pressed. When the main MainForm window opens, it will no longer be active, and the actions can only be performed in the TicketsForm window. It has two modes being accessible only if the login has been done beforehand.

### **6.3.1. Client mode**

Using the session client, when opening the window, only the tickets purchased by him will be displayed in the ticket display area.

#### **6.3.1.1. Cancel Ticket**

When pressing this button, it will be checked if a single ticket is selected, taking the clues of all the selected tickets, a facility offered by the JList component used to display the tickets.
If 0 or more tickets have been selected, an error message will be displayed so that the process can be resumed. If only one has been selected, the ticket identification will continue. As in sub-item 6.1.1.6 and here each ticket is a string. So split by the # character and take the numeric value after it. That value will represent the ticket id in the ticket table. After this id has been extracted it will:
- identify the ticket in the database
- the event to which it refers will be identified
- the ticket counter available for the respective event will be increased by 1 if that event still exists
- the ticket will be deleted from the database
- the rest of the remaining tickets will be recharged

#### **6.3.1.2. Show events**

When this button is pressed, all tickets in the database that the session client has will be retrieved using the call of the showAllTickets () function, which will call the getClientTickets (clientId) function of the client service.


#### **6.3.1.3. Search Ticket Box**

It works in the same way as the event search box in the main window described in point 6.1.1.3 with the specification that now the reporting will be done to the Ticket object instead of the Event object.

#### **6.3.1.4. Ticket display area**

It works in the same way as 6.1.1.6. The difference is that here no ticket will be set with a distinct color and that there is only one # character that will ensure the obtaining of the primary key after the split. Also the reporting will be done to the Ticket type object instead of the Event object.

#### **6.3.1.5. The detailed ticket display panel**
It works in the same way as 6.1.1.7 except that there are no specific labels here. All labels will always be displayed. Also, the reporting will be done to the Ticket type object instead of the Event object.


## **6.4. AddEventForm**

Represents the window that opens when one of the Add Event / Update Event buttons is pressed. When opened, the main MainForm window will no longer be active and only actions can be performed in the AddEventForm window. This form is accessible only when an organizer is logged in, because only an organizer can add and update events.

### **6.4.1. Adding a new event**

Pressing the Add Event button will open the AddEventForm window with empty fields. The organizer will be able to enter the necessary data for the new event, and when he presses the Add Event button, the following will happen:
- Check if the fields have errors as follows:
o Check if name, city, country, street, phone + the two specific fields depending on the type of event are empty
o Check if the value of price and tickets no is greater than 0. You can enter comma values ​​for tickets no but you will convert to an integer value.
o Check if the date is entered by checking if a day, a month and a year are selected. At this time the verification of the correctness of the date entered is not performed so that a past date can be entered or a non-existent day in a month can be selected (for example the 30th day of February).
o Checks if an event type is selected. If an event type is selected, the fields specific to that event will be displayed by setting the specific component visibility to true. If it is decided to change the type of event, the same principle is applied so that all specific components will be hidden by setting the visibility to false and only those for the selected event will be displayed.
- If the fields have errors the field label will be set to red to highlight that something is wrong otherwise we will move on to the next step. As long as the errors are not correct, it will not be possible to proceed to the next step.
- Data will be extracted from fields in internal variables
- The address object will be created using the fields city, country, street, phone and will be inserted in the database
- The address of the previously entered address is taken from the database
- Depending on the type of event selected, a Music, Sport or Cultural object will be created using the values ​​of the remaining fields and the id of the previously entered address (represents the foreign key)
- Enter the object in the database in the table corresponding to the type of event
and the message Created type Event + nameEvent is logged using the audit class
- The events are reloaded in the event display area so that the new event appears

### **6.4.2. Modifying an event**

Before opening the form it will be checked how many events are selected for the update. It is necessary that a single event be selected otherwise a corresponding error message will be displayed. After a single event has been selected for the update, the sequence of actions will be similar to that in 6.4.1. The initial difference is that here, when opened, the window will be filled with the dates of the selected event. The next steps that are executed when clicking on the Update Event button will be executed in the same order as in Add Event, the difference being that no object or event type object will be created here, but the existing ones will be updated.
However, an important observation must be mentioned. No event type object will be created unless the event type is changed. Thus, if at the update step it is decided to change the type of event, for example from Music in Sport, the old event will be deleted from the database and a new event corresponding to the new selected type will be created.

# **7. Launch the application**

In the helpers folder, there are two jar elements and two sql files. The application can be launched in two ways, local and remote.

## **7.1. Local running**

By creating a local database and running mds_local.jar.

### **7.1.1. Creating a local database**

Because the application uses a MySQL database, the following steps are required:
- a MySQL server is installed on the computer that will run the application
- to create a database named database_mds
- To create a root user without a password who can access the newly created database
- Run create_tabels.sql which will create the initial tables
- Run initial_data.sql which loads some test data with which the application can be tested

### **7.1.2. Running the application locally**
If steps 7.1.1 have been completed you can run mds_local.jar. In order to do this, it is necessary to have java installed on your personal computer (including Java SDK).

## **7.2. Run remote**

The only difference from the local run is that the remote run is linked to an existing database, which means that you can download and run mds_remote.jar, without the need for steps from 7.1.1. It is also necessary to install the java as in 
7.1.2.

## **7.3. Changing credentials**

If for some reason there were errors in creating the database with the requested name or the creation of the requested user, the source code can be downloaded and the credentials in the DatabaseConnection can be modified in order to be able to connect locally. It is also necessary to use a build tool to be able to compile the source code and run the application.

## **7.4. Different local vs remote**

The remote run variant contains a lag of up to 4 - 5 seconds, which makes testing the application unsuitable because the database is stored on an external server, which makes it difficult to retrieve data. Locally the execution is executed instantly but a previous configuration of the database is necessary in order to be able to execute the application.