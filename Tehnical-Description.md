The program was designed to consist of a basic component and three distinct components built on the basic one.

**The basic component** is the first created and consists of **domain + general** packages. Thus, here are the entities used in the application on the basis of which the program obtains its functionality.

The other three components are the component that connects to the database _**(lib folder + domain package + repository package)**_, the component that represents the interface _**(view package)**_, and the intermediate component _**(services package)**_ that connects the two previously mentioned. These components have been developed independently of each other so that subsequent modifications are as simple and efficient as possible. For example, if you change the storage mode, only the repository classes should be changed, and if you change the GUI, only the view components should be changed.

We can distinguish 6 packages:

# **1. Domain**

This package contains the entities (objects) used in the program, these being the tickets, the three types of events, the clients, the organizers, the addresses, and the locations.

# **2. General**

It contains the two interfaces used, the abstract event class and the two comparators (one for price and one for date). These comparators are used when sorting in the GUI interface.

# **3. Connection**

It contains only the class that deals with connecting to the database and sending queries to it. In this class, you can change or add other credentials for the connection to the database and you can also intervene in the way queries are made in it. The _**DatabaseConnection**_ class works with the driver for the _**MySQL connector**_ (located in the _lib_ folder) to be able to connect to the _MySQL_ database.

For this program, we chose to use a MySQL database which we chose to operate from the phpMyAdmin interface using XAMPP. The structure of the database consists of 7 tables, these being:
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

It contains the classes that deal with database transactions. Together with the connection package, this package forms the component that connects to the database. Each off-site class (because it was not needed) has its own repository. Also, the three types of events have a single repository class. The repository classes implement the _**DatabaseManipulation <T>**_ interface to keep the basic functions required for each object and also each of them contains independent functions according to the need of each type of object. For example, clients and organizers have _login_ functions and _exist_ to log in or to check if there is already an account associated with certain credentials.

These functions in the repository classes are called only in the service classes of each object. Also, the courts of these classes exist only in the service classes. So no other component of the program communicates directly with the repository.

# **5. Services**

It contains the classes that represent the intermediate component, ie the component that makes the connection between the view part and the data storage/retrieval part of the database. There is a service class for each repository class plus an audit class _**(AuditService)**_ and the main one called _**CompanyService**_.
Each service class that has its correspondence in the repository implements exactly the same functions in the repository, calling those in that class. Thus, these are only intermediate classes, being used in the program to reach the repository ones.

_**AuditService**_ has the role of logging certain messages in a file (logs.csv) depending on the actions in the program, such as creating a client account, adding an event, etc.

_**CompanyService**_ is the main class of this program. It contains instances of all service classes plus two variables that contain the login sessions, one for the client and one for the organizer. The instance of this class is created in the main function when the program is run and is transmitted as a parameter to the main GUI form to facilitate the actions within it. Thus, any action on the part of the GUI will pass through the CompanyService, which will request actions from the services, following which they will request actions from the repository and subsequently reaching the database.

# **6. View**

It contains the forms that make up the GUI part of the application. Practically everything related to the graphical interface can be found in this package (both the form created with the IDEA tool and the classes that contain the source code). By form, we refer to the windows that appear.

There are 4 forms:

## **6.1. MainForm**

Which is the main window that opens when the program runs. All inputs in this form that request data entry contain a place-holder that is deactivated when the box is clicked. If no placeholder value is entered, the placeholder will be replaced. This type of placeholder works by creating focus listeners. So when you reach with the mouse and click, the component receives the focus and thus the place-holder is deactivated. When the focus is lost, it is activated only if nothing has been entered.
Depending on the actions performed in the program, the main window has 3 modes.


### **6.1.1. Visitor mode**
#### **6.1.1.1. Login as Client / Login as Organizer**

These buttons use a simple mechanism. The person who wants to log in enters the credentials and presses one of the two login buttons depending on the account they want to log in to. These are connected, via the _CompanyService_ instance, to the _login _and _exist _functions of the _ClientService/OrganizerService_ service classes. As previously specified, these classes will link to the repository classes that will perform the necessary transactions to verify that logging can be done. If it can be done then _CompanyService _will update its client or organizer instance and switch to login mode. The login method involves hiding and displaying certain fields for the client or organizer. This is done by setting the visibility to _false/true_ when the login is successful. If the login is not successful, an information message will be displayed near the credential entry area so that the process can be resumed or a new account created.

#### **6.1.1.2. New client account / New organizer account**

You can create a new account for the _organizer/client_ by pressing one of these two buttons. When you click, a new form will open, namely the _**UpdateAccountForm**_ form. Its detail will be realized in a later subpoint but it is worth mentioning that when it opens the access to the main window _MainForm _will be restricted. Thus, until the current account creation window is closed, it will be the only one in which actions can be performed. This is done by setting the set to enable attribute to false for the window from which the call was made, making it temporarily inaccessible.

####  **6.1.1.3. Search Event Box**

It works independently of the rest of the filters and does not react when the _Show Events_ button is pressed. It is operated as data is entered into it, there is a _key listene_r that searches as characters are typed in the search box. The search for each value is done in the database, so what is displayed at a certain time in the main event display panel does not matter. Thus, the mode of operation is as follows:
- Extract the value from the search box
- All events are extracted from the database
- It is checked for each event if the searched value is found in the event data. This is done by transforming the event data into a string, in which the previous search will be performed. If the value is found the event is selected for the final display step, otherwise it is ignored
- All selected events are displayed

#### **6.1.1.4. Show Events**

As I have in step **6.1.1.3** the filter area works independently of the search area. However, here too the filtering will be done based on all the events in the database. The way it works is the following:
- check which types of events are checked and are extracted from the database (if there are none checked, all are considered)
- if there are data in the organizer field and the city field, check which of the previously taken events do not contain these values ​​and delete them (if both are entered, they must contain both)
- check that they exceed the price selected at the _price _if it is > 0 (for values ​​<= 0 the value in the _price _box is not taken into account).
- check if the sort boxes are checked. If none is checked the result is displayed, if both are checked the price is sorted and then after the date otherwise only the selected sort is done. Sorting is done by calling the _EventComparatorByPrice _and _EventComparatorByDate _comparators in the general package.
- the events that fulfilled the previous conditions are displayed in the order obtained after the sortings (if necessary).


#### **6.1.1.5. Reset Filters**

Reset all filters by setting the checkboxes to false (unchecked), the price to 0, and for the organizer and city, the default place-holder is set.

####  **6.1.1.6. Event display area**

It consists of a JPanel component in which a JList component has been inserted. The JList component works on the basis of a model, this model actually representing a string vector. Thus each row in this list is actually a string generated with the _presentationPrint()_ function existing in the Event abstract class and the extended classes in it.
This component will display all the events in the database (at the initial loading of the program), all the events that correspond to the value in the search box (later, if necessary), or all the events that correspond to the selected filters (later, if necessary ).

Because each row is a string, it is understood that it is difficult to identify the event. So the solution we chose was to add at the beginning of each row an EventId marker: x # y # which has an important role because the integer numeric data x and y help to identify the event in the database. Y represents the table of the type of event (1 for musical events, 2 for sports and 3 for cultural ones), and x represents the id of the event in the respective table. Thus, in order to identify an event, a split string is made after the # character in order to obtain the two values ​​x and y, after which the event is identified in the database. This identification is necessary when selecting an event using the mouse (by clicking) or the arrows on the keyboard.

The mode of operation is as follows:
- Select the desired event. Use the mouse click or the arrow keys on the keyboard. The JList component thus has two listeners, one for the mouse and one for the key, and when one of the two is triggered, the selected string will be taken over (the facility offered by the JList component by taking over the indexes of the selected strings). If several events are selected at the same time (possible feature), only the first selected event will be retrieved.
- the event will be identified in the database by splitting by the character # and will be identified according to the x and y values ​​mentioned above
- the details about the selected event will be set in the detailed display panel

Also, as a small observation, when an event has the number of tickets available = 0 so it is a SOLD OUT event, it will be colored red using the setCellRender attribute of the JList component.

#### **6.1.1.7. The detailed event display panel**

All fields are labels, those on the first column being fixed while those on the second column are set when an event is selected according to the previous point. The way the data is displayed is the following:
- Select the event using the mouse or arrow on the keyboard and identify the event according to point 6.1.1.6
- Extract the data of the basic event and set the labels accordingly
- The type of event is identified
- Depending on the type of event, certain specific labels will be displayed as follows:
                 Music: genre/training
                 Sport: Home / Guest /
                 Cultural: Cultural type / Guests
   and using the setVisible attribute with true/false values ​​as needed.
- a specific picture representing the type of event is set.

Also, as an observation, when no event is selected, no value will be displayed in the second column.

### **6.1.2. Client mode**
Switching to client mode is done only from visitor mode, entering valid data for login. When logging in immediately, ie when clicking on the Login as Client button, after successfully passing the credential verification step, the Login as Client / Login as Organizer / New client account / New organizer account buttons will be hidden. the visibility of the components is false and the Buy Ticket / View Tickets / Update Account / Logout buttons will be displayed, setting the visibility of the components to true. It is also very important that the client session from CompanyService will be set, the client is the one identified in the database by the credentials entered.