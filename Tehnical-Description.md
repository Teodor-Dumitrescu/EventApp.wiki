The program was designed to consist of a basic component and three distinct components built on the basic one.

**The basic component** is the first created and consists of **domain + general** packages. Thus, here are the entities used in the application on the basis of which the program obtains its functionality.

The other three components are the component that connects to the database _**(lib folder + domain package + repository package)**_, the component that represents the interface _**(view package)**_, and the intermediate component _**(services package)**_ that connects the two previously mentioned. These components have been developed independently of each other so that subsequent modifications are as simple and efficient as possible. For example, if you change the storage mode, only the repository classes should be changed, and if you change the GUI, only the view components should be changed.

We can distinguish 6 packages:

# **1. Domain**

This package contains the entities (objects) used in the program. These are _Ticket_, the three types of events, _Client, Organizer, Address_, and _Location_.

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

Which is the main window that opens when the program runs. All inputs in this form that request data entry contain a place-holder that is deactivated when the box is clicked. If no place-holder value is entered, the place-holder will be replaced. This type of place-holder works by creating focus listeners. So when you reach with the mouse and click, the component receives the focus and thus the place-holder is deactivated. When the focus is lost, it is activated only if nothing has been entered.

Depending on the actions performed in the program, the main window has 3 modes.


### **6.1.1. Visitor mode**
#### **6.1.1.1. Login as Client / Login as Organizer**

These buttons use a simple mechanism. The person who wants to log in enters the credentials and presses one of the two login buttons depending on the account they want to log in to. These are connected, via the _CompanyService_ instance, to the _login _and _exist _functions of the _ClientService/OrganizerService_ service classes. As previously specified, these classes will link to the repository classes that will perform the necessary transactions to verify that logging can be done. If it can be done then _CompanyService_ will update its client or organizer instance and switch to login mode. The login method involves hiding and displaying certain fields for the client or organizer. This is done by setting the visibility to _false/true_ when the login is successful. If the login is not successful, an information message will be displayed near the credential entry area so that the process can be resumed or a new account created.

#### **6.1.1.2. New client account / New organizer account**

You can create a new account for the _organizer/client_ by pressing one of these two buttons. When you click, a new form will open, namely the _**UpdateAccountForm**_ form. Its detail will be realized in a later subpoint **(6.2.)** but it is worth mentioning that when it opens the access to the main window _MainForm_ will be restricted. Thus, until the current account creation window is closed, it will be the only one in which actions can be performed. This is done by setting the _enabled_ attribute to false for the window from which the call was made, making it temporarily inaccessible.

####  **6.1.1.3. Search Event Box**

It works independently of the rest of the filters and does not react when the _Show Events_ button is pressed. It is operated as data is entered into it, because it is actioned by a _key listener_ that searches as characters are typed in the search box. The search for each value is done in the database, so what is displayed at a certain time in the main event display panel does not matter. Thus, the mode of operation is as follows:
- extract the value from the search box
- all events are extracted from the database
- it is checked for each event if the searched value is found in the event data. This is done by transforming the event data into a string, in which the previous search will be performed. If the value is found the event is selected for the final display step, otherwise it is ignored.
- all selected events are displayed

#### **6.1.1.4. Show Events**

As in step **6.1.1.3** the filter area works independently of the search area. However, the filtering will be done based on all the events in the database like in the search step. The way it works is the following:
- check which types of events are checked and extracts them from the database (if there are none checked, all are considered)
- if there are data in the organizer field and the city field, check which of the previously taken events do not contain these values ​​and delete them (if both are entered, they must contain both)
- eliminate events below the price of the _starting price_ if _starting price_ is > 0 (for values ​​<= 0 the value in the _starting price_ box is not taken into account).
- check if the sort boxes are checked. If none is checked the result is displayed, if both are checked events are sorted by price and then after the date otherwise only the selected sort is done. Sorting is done by calling the _EventComparatorByPrice_ and _EventComparatorByDate_ comparators from the _general package_.
- the events that fulfilled the previous conditions are displayed in the order obtained after sorting (if necessary).


#### **6.1.1.5. Reset Filters**

Reset all filters by setting the _checkboxes_ to false (unchecked), the price to 0, and for the organizer and city, the default place-holder is set.

####  **6.1.1.6. Event display area**

It consists of a _JPanel_ component in which a _JList_ component has been inserted. The _JList_ component works on the basis of a model, this model actually representing a string vector. Thus each row in this list is actually a string generated with the _presentationPrint()_ function existing in the _Event_ abstract class and the extended classes in it.

This component will display all the events in the database (at the initial loading of the program), all the events that correspond to the value in the search box (later, if necessary), or all the events that correspond to the selected filters (later, if necessary ).

Because each row is a string, it is understood that it is difficult to identify the event. So the solution we chose was to add at the beginning of each row an _**EventId**_ marker: _**x # y #**_ which has an important role. The integer numeric data **x** and **y** help us to identify the event in the database. **Y** represents the table of the type of event (1 for musical events, 2 for sports, and 3 for cultural ones), and **x** represents the id of the event in the respective table. Thus, in order to identify an event, a split string is made after the **#** character in order to obtain the two values ​​**x** and **y**, after which the event is identified in the database. This identification is necessary when selecting an event using the mouse (by clicking) or the arrows on the keyboard.

The mode of operation is as follows:
- Select the desired event. Use the mouse click or the arrow keys on the keyboard. The _JList_ component thus has two listeners, one for the mouse and one for the key, and when one of the two is triggered, the selected string will be taken over (the facility offered by the _JList_ component by taking over the indexes of the selected strings). If several events are selected at the same time (possible feature), only the first selected event will be retrieved.
- the event will be identified in the database by splitting by the character **#** and will be identified according to the **x** and **y** values ​​mentioned above
- the details about the selected event will be set in the detailed event display panel

Also, as a small observation, when an event has the number of tickets available = 0 (so it is a SOLD OUT event), it will be colored red using the _setCellRender_ attribute of the _JList_ component.

#### **6.1.1.7. The detailed event display panel**

All fields are labels, those on the first column being fixed while those on the second column are set when an event is selected according to the previous point. The way the data is displayed is the following:
- select the event using the mouse or arrow on the keyboard and identify the event according to point 6.1.1.6
- extract the data of the basic event and set the labels accordingly
- the type of event is identified
- depending on the type of event, certain specific labels will be displayed as follows: _**Music**_ (genre/training), 
_**Sport**_ (Home / Guest), _**Cultural**_ (Cultural type / Guests) using the _setVisible_ attribute with _true/false_ values ​​as needed.
- a specific picture representing the type of event is set.

Also, as an observation, when no event is selected, no value will be displayed in the second column.

### **6.1.2. Client mode**

Switching to client mode is done only from visitor mode, entering valid data for login. When logging in immediately, ie when clicking on the _Login as Client_ button, after successfully passing the credential verification step, the _Login as Client / Login as Organizer / New client account / New organizer account_ buttons will be hidden by setting the visibility of the components to false and the _Buy Ticket / View Tickets / Update Account / Logout_ buttons will be displayed, setting the visibility of the components to true. It is also very important that the client session from _CompanyService_ will be set (the client is the one identified in the database by the credentials entered).

#### **6.1.2.1. Buy Ticket**

When this button is pressed, the following happens:
- It will be checked if there is only one selected event in the event display area. This is done by taking all the indices of the selected events in a vector, a feature that exists as an attribute of the _JList_ component. Thus if the length of the vector will be different from 1 an error message will be displayed.
- If only one event will be selected, it will move to the stage of checking the available number of seats on the selected event. Thus if this is SOLD OUT also an error message will be displayed.
- If more seats are available, the ticket object will be created.
- The ticket type object created previously will be linked to the selected event and to the session client.
- The object will be added to the database and the message _Sold Ticket + ticketIdentifier_ will be logged in using _AuditService_
- A confirmation message will be displayed informing the customer that the ticket has been purchased.

#### **6.1.2.2. View Tickets**

When clicking, a new form will open, namely the _TicketsForm_ form. Its detail will be realized at a later subpoint **(6.3.)** but it is worth mentioning that when this form opens the behavior will be exactly the one from **6.1.1.2.** regarding the access of the main window.

#### **6.1.2.3. Update Account**

Update Account offers the same functionality as the _New client account_ button described in subsection **6.1.1.2.** This will open the same _UpdateAccountForm_ form, the access behavior to the main window being the same. The major difference is that when opening this form its fields will be filled in using the session client data. Thus while at **6.1.1.2.** the form has empty fields here that will already be filled in. Also, the _username_ field cannot be changed, because it was wanted for each client to have a unique username for easier identification in the database. The way to fill in the fields is to extract the data from the session client and set the values ​​for the existing components in this form.

#### **6.1.2.4. Logout**

Logout has a simplistic functionality and involves resetting the session client to null (so no one is logged in) and returning to visitor mode, performing the reverse steps from logging into client mode, and show/hide certain fields.

#### **6.1.2.5. Event display area**

As in **6.1.1.6.**

#### **6.1.2.6. Detailed event display panel**

As in **6.1.1.7.**

### **6.1.3. Organizer Mode**

Switching to the organizer mode is done only from the visitor mode, entering valid data for login. At the time of login, ie when clicking on the _Login as Organizer_ button, after successfully passing the credentials step, this mode will hide the _Login as Client / Login as Organizer / New client account / New organizer account / Remain filters, sort checkboxes, organizer, city, and price filters_ by setting components visibility to false and _View Sold Tickets / Update Account / Logout / Update Event / Add Event / Remove Events_ buttons will be displayed by setting component visibility to true. It is also very important that the organizer session from _CompanyService_ will be set (the organizer is the one identified in the database by the credentials entered).

#### **6.1.3.1. View Sold Tickets**

The action of launching the _TicketsForm_ form is the same as in **6.1.2.2.** The differences in display and internal functionality are detailed in the sub-item **6.3** _TicketsForm_.

#### **6.1.3.2. Update Account**

As in **6.1.2.3** with the specification that now there is a session organizer instead of a session client.

#### **6.1.3.3. Logout**

As in **6.1.2.4.** with the specification that now there is a session organizer instead of a session client.

#### **6.1.3.4. Add Event**

When you click, a new form will open, namely the _AddEventForm_ form. Its detailing is done in sub point **6.4.** _AddEventForm_ and it is worth mentioning that when this form opens the behavior will be exactly the one from **6.1.1.2.** regarding access to the main window.

#### **6.1.3.5. Update Event**

At the moment of pressing, a check will be made in the style of the one from **6.1.2.1.** to check if is only one event selected. The part with the number of available tickets will not be considered. After an event is selected, a new form will open as in **6.1.3.4.** with the specification that now the fields will already be completed with the event selected data like in **6.1.2.3.**

#### **6.1.3.6. Remove Events**

When the button is pressed, it is checked if there is an event selected, otherwise an error will be displayed. If at least one selected event exists then the next step will be to delete the selected events as follows:
- The event is identified in the database by splitting after **#** as in point **6.1.1.6**
- Extract the event address id from the address table.
- The event is deleted.
- The event address is deleted.
- The process is resumed for the remaining selected events if any.
- The remaining events for the session organizer are displayed.

#### **6.1.3.7. Event display area**

As in **6.1.1.6** with the important specification that now not all the events in the database are displayed but only the events of the session organizer.

#### **6.1.3.8. The detailed event display panel**

As in **6.1.1.7.**

## **6.2. UpdateAccountForm**

Represents the window that opens when one of the buttons _New Client Account / New Organizer Account / Update Account_ is pressed. When the window opens, the _MainForm_ will no longer be active and only actions can be performed in the _UpdateAccountForm_ window. It has three modes.

### **6.2.1. Visitor mode**

This is represented by a window with blank fields that opens when you click on the _New Client Account / New Organizer Account_ buttons. Its name is _Create Client Account / Create Organizer Account_ and contains the _Create client account / Create organizer Account_ button. In this way, the purpose of this window is to allow the entry of data for the creation of a new client/organizer account. The difference between the call using the _New Client Account vs New Organizer Account_ button is that the first one will create a client account and two extra fields will be displayed (_age and gender_), while the second one will allow the creation of an organizer account and will not display the _age_ and _gender_ fields. This display/hiding of the fields is done by setting their visibility to true/false.

#### **6.2.1.1. Create Client Account**

When you press this button, you will start checking all the existing fields in this window. The purpose is to check if there are blank fields if the _age_ is in the expected range (the expected range is 14-150) and if _gender_ is selected. For this purpose, the _checkFields()_function is used, which checks these fields. Thus for the corresponding components for taking over the data for _username, password, name, city, country, street, phone_ it is checked if something is entered while for the _age_ it is checked if the value is between 14 and 150, and for _gender_ it is checked if it is selected male or female. At the end of the evaluation, all the labels of the components that do not meet the conditions will be set in red to highlight that there is an error.

Thus the steps executed after pressing the button are
- Fields check.
- Setting errors if necessary.
- If there were no errors, the data from the fields are taken in internal variables.
- Create an address object using data from _city, country, street, and phone_.
- This address object is inserted in the database and its primary key _address_id_ is obtained
- A _client_ type object is created using the data from the rest of the fields and the id of the previously inserted address which in the case of the client table represents a foreign key.
- The client is added to the database.
- An _Added Client + username_ log message is displayed using the audit class
- Close the window and return control of the main window.

#### **6.2.1.2. Create Organizer Account**

Execute the same steps as in **6.2.1.1.** with the difference that here the field of _age_ and _gender_ no longer exists and that instead of a client object an object of the organizer type will be created.

### **6.2.2. Client mode**

When a customer is logged in, if they click on _Update Account_, the _UpdateAccountForm_ form will open. The initial difference from the visitor mode is that the window name will be _Update Client Account_ and that all fields will be filled in by taking the session client data and setting the fields with those values.
In the next step, you can enter new values ​​in each field (you can delete or add). When it is considered that everything is correct, click the _Update Account_ button which, when checking the fields, works as the N_ew Client Account_ button described in subsection **6.1.1.2.** In the second stage, after the fields are valid, new objects such as address and the client will not be created as in **6.2.1.1**, but the existing ones will be updated, after which they will be updated in the database also using the update function from the repository of each. Also, the log message will be changed to U_pdate Client + name_.

### **6.2.3. Organizer Mode**

As in the client mode described in **6.2.2.** with the specification that here everything will relate to the organizer object instead of the client object and that the elements _age_ and _gender_ no longer exist.


## **6.3. TicketsForm**

Represents the window that opens when one of the _View Tickets / View Sold Tickets_ buttons is pressed. When the window opens the _MainForm_ will no longer be active, and the actions can only be performed in the _TicketsForm_ window. It has two modes being accessible only if the login has been done previously.

### **6.3.1. Client mode**

Using the session client, when opening the window, only the tickets purchased by him will be displayed in the ticket display area.

#### **6.3.1.1. Cancel Ticket**

When pressing this button, it will be checked if a single ticket is selected, taking the indexes of all the selected tickets, a facility offered by the _JList_ component used to display the tickets.
If 0 or more than 1 tickets have been selected, an error message will be displayed so that the process can be resumed. If only one has been selected, the ticket identification will continue. As in sub-item **6.1.1.6** and here each ticket is a string. So this will be split by the **#** character and take the numeric value after it. That value will represent the ticket id in the ticket table. After this id has been extracted it will:
- Identify the ticket in the database.
- The event to which it refers will be identified.
- The available tickets counter for the respective event will be increased by 1 if that event still exists.
- The ticket will be deleted from the database.
- The rest of the remaining tickets will be displayed.

#### **6.3.1.2. Show events**

When this button is pressed, all tickets from the database that the session client has will be retrieved using the call of the _showAllTickets()_ function, which will call the _getClientTickets(clientId)_ function of the client service.


#### **6.3.1.3. Search Tickets Box**

It works in the same way as the event search box in the main window described in point **6.1.1.3** with the specification that now the reporting will be done to the Ticket object instead of the Event object.

#### **6.3.1.4. Ticket display area**

It works in the same way as **6.1.1.6.**. The difference is that here no ticket will be set with a distinct color and here is only one **#** character that will ensure the obtaining of the primary key after the split. Also, the reporting will be done to the Ticket type object instead of the Event object.

#### **6.3.1.5. The detailed ticket display panel**

It works in the same way as **6.1.1.7** except that here are no specific labels. All labels will always be displayed. Also, the reporting will be done to the Ticket type object instead of the Event object.


## **6.4. AddEventForm**

Represents the window that opens when one of the _Add Event / Update Event_ buttons is pressed. When the window opens, the _MainForm_ window will no longer be active and actions can be performed only in the _AddEventForm_ window. This form is accessible only when an organizer is logged in because only an organizer can add and update events.

### **6.4.1. Adding a new event**

Pressing the _Add Event_ button will open the _AddEventForm_ window with empty fields. The organizer will be able to enter the necessary data for the new event, and when he presses the _Add Event_ button, the following will happen:
- Check if the fields have errors as follows:
   - Check if _name, city, country, street, phone_ + the two specific fields depending on the type of event are empty
   - Check if the value of _price_ and _tickets nr_ is greater than 0. You can enter float values ​​for _tickets nr_ but will be converted to an integer value.
    - Check if the _date_ is entered by checking if a day, a month and a year are selected. At this time the verification of the correctness of the _date_ entered is not performed so that a past date can be entered or a non-existent day in a month can be selected (for example the 30th day of February).
    - Checks if an event type is selected. If an event type is selected, the fields specific to that event will be displayed by setting the specific component visibility to true. If it is decided to change the type of event, the same principle is applied so that all specific components will be hidden by setting the visibility to false and only those for the selected event will be displayed.
- If the fields have errors the field label will be set to red to highlight that something is wrong otherwise we will move on to the next step. As long as the errors are not corrected, it will not be possible to proceed to the next step.
- Data will be extracted from fields in internal variables.
- The address object will be created using the fields _city, country, street, phone_ and will be inserted in the database.
- The _address_id_ of the previously entered address is taken from the database.
- Depending on the type of event selected, a _Music_, _Sport_ or _Cultural_ object will be created using the values ​​of the remaining fields and the id of the previously entered address (represents the foreign key).
- Enter the object in the database in the table corresponding to the type of event and the message _Created type Event + nameEvent_ is logged using the audit class.
- The events are reloaded in the event display area so that the new event will appear.

### **6.4.2. Modifying an event**

Before opening the form it will be checked how many events are selected for the update. It is necessary that a single event is selected otherwise a corresponding error message will be displayed. After a single event has been selected for the update, the sequence of actions will be similar to that in **6.4.1.** The initial difference is that here when it opens, the window will be filled with the data of the selected event. The next steps that are executed when clicking on the _Update Event_ button will be executed in the same order as in _Add Event_, the difference being that no object or event type object will be created here because the existing ones will be updated.

However, an **important observation** must be mentioned. No event type object will be created unless the event type is changed. Thus, if at the update step it is decided to change the type of event, for example from Music in Sport, the old event will be deleted from the database and a new event corresponding to the newly selected type will be created.

# **7. Launch the application**

In the _helpers_ folder, there are two _jar_ elements and two _SQL_ files. The application can be launched in two ways, local and remote.

## **7.1. Local running**

By creating a local database and running _mds_local.jar_.

### **7.1.1. Creating a local database**

Because the application uses a _MySQL_ database, the following steps are required:
- A MySQL server must be installed on the computer that will run the application
- Create a database named _database_mds_
- Create a _root_ user without a password who can access the newly created database.
- Run _create_tables.sql_ in SQL client which will create the initial tables.
- Run _initial_data.sql_ in SQL client which loads some test data with which the application can be tested.

### **7.1.2. Running the application locally**

If steps **7.1.1** have been completed you can run _mds_local.jar_. In order to do this, it is necessary to have _java_ installed on your personal computer (including _Java SDK_).

## **7.2. Run remote**

The only difference from the local run is that the remote run is linked to an existing database, which means that you can download and run _mds_remote.jar_, without doing **7.1.1**. It is also necessary to install java as in 
**7.1.2.**

## **7.3. Changing credentials**

If for some reason there were errors in creating the database with the requested name or the creation of the requested user, the source code can be downloaded and the credentials in the _DatabaseConnection_ can be modified in order to be able to connect locally. It is also necessary to use a build tool to be able to compile the source code and run the application.

## **7.4. Differences between local vs remote**

The remote run variant contains a lag of up to 4 - 5 seconds, which makes testing the application unsuitable because the database is stored on an external server, which makes it difficult to retrieve data. Locally the execution is executed instantly but a previous configuration of the database is necessary in order to be able to execute the application. There are no other differences between these two types.

## **7.5 Database connection problems**

When the program starts will try 5 times to connect to the database with a delay of 5 seconds between attempts. So it will try once and then go into sleep for 5 seconds and continue for 4 more times if the connection has not been established.

If the connection has been established the program will load its data and opens it.

Also during the run to each operation that involves working with the database, it will be checked if the connection is open (if the database is accessible) by sending a test query to it. If an error results it means that the database is not accessible and will try 5 times to reconnect in the same way as previously described.

If the program cannot be reconnected, it will be forced to stop.

Each time the reconnection is requested (if necessary) the connection counter _connexionAttempts_ will be reset to 0. Thus each time the connection fails it will try a _maximConnexionAttempts_ (which is set to 5 in _DatabaseConnection_) attempts to reconnect. For this reason, in some situations, the program may seem to freeze.