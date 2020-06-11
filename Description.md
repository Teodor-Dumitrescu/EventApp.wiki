## General description

Our application is a platform with the goal of letting event organizers easily share their events, and clients buy tickets to those events. It is written in java and it is connected to a database hosted on a remote server.

The application is run by double-clicking on the "Ticket Selling" .exe. A window like the one below will show up. It is the main window of the application.

![mainwindow](https://user-images.githubusercontent.com/48453930/84370854-81afe100-abe1-11ea-804f-89d66f8cf1d5.png)

### I. Components of the main window:

![mainwindow - Copy](https://user-images.githubusercontent.com/48453930/84372127-55955f80-abe3-11ea-9dbe-377cf9485008.png)

1. **Main Event Panel** where all events registered in the application are displayed, one event on one line.
2. **Secondary Event Panel** where more details about a selected event are displayed. (click on one line from the Main Event Panel).
3. **Filter Events Panel** where you can add multiple filters and then click on "Show Events". The list of events in the Main Event Panel will be filtered and only events fulfilling the filter conditions will be displayed.
4. **Search Event Textbox** where you can type a keyword and only events containing that keyword (in any of their fields, not just name) will be displayed in the Main Event Panel.
5. **Credential Textboxes** where you write your username and password before logging into your client/organizer account.
6. **Login as client Button** on which you click to log into your client account.
7. **Login as organizer Button** on which you click to log into your organizer account.
8. **New client account Button** on which you click to create a new client account. The following window will appear:

(After you fill all the fields, click on "Create Client Account" and your account will be created)

![createclient](https://user-images.githubusercontent.com/48453930/84374816-41ebf800-abe7-11ea-8e15-c10b97e0f4dd.png)

9. **New organizer account Button** on which you click to create a new organizer account. The following window will appear:

(After you fill all the fields, click on "Create Organizer Account" and your account will be created)

![createorganizer](https://user-images.githubusercontent.com/48453930/84375120-bde64000-abe7-11ea-9fb5-0411537a2137.png)

### II. Components of the client window:

![client](https://user-images.githubusercontent.com/48453930/84373967-01d84580-abe6-11ea-9211-f447a73712fb.png)

1. **Buy Ticket Button** on which you can click after selecting an event from the Main Event Panel and one ticket for that event will be added to your inventory.
2. **View Tickets Button** on which you can click to see all of your tickets. The following window will appear:

![tickets](https://user-images.githubusercontent.com/48453930/84375390-29c8a880-abe8-11ea-81b8-f91109b2bcf7.png)

You can display only tickets with a keyword in any of their fields, by writing the keyword into the "Search Ticket" textbox. You can also click on one of your tickets and then click on "Cancel Ticket" and your ticket will be cancelled.

3. **Update Account Button** on which you can click to update your account information. The following window will appear:

![updateclient](https://user-images.githubusercontent.com/48453930/84375396-2cc39900-abe8-11ea-8167-447946a8fd21.png)

You can change your information and the click on "Update Account" or just click on "Delete Account" and your client account will be permanently deleted.

4. **Logout Button** on which you can click in order to be logged out of your client account and redirected to the main window.

### III. Components of the organizer window:

![organizer](https://user-images.githubusercontent.com/48453930/84376042-1cf88480-abe9-11ea-90ad-2dd17d3290e1.png)

1. **Main Organizer Event Panel** where all events organized by the logged in organizer are displayed.
2. **Secondary Organizer Event Panel** where more details about a selected event are displayed. (click on one line from the Main Organizer Event Panel).
3. **Search Event Textbox** where you can type a keyword and only events containing that keyword (in any of their fields, not just name) will be displayed in the Main Organizer Event Panel.
4. **Filter Events Panel** where you can select only a subset of the event types and then click on "Show Events". The list of events in the Main Organizer Event Panel will be filtered and only events of the types selected will be displayed.
5. **Update Event Button** on which you can click to update the information regarding one of your events (you must click on the event first). The following window will appear:

(After you change any details regarding the event, click on "Update" and the event will be updated).

![updateevent](https://user-images.githubusercontent.com/48453930/84384687-00fbdf80-abf7-11ea-81c3-b631eadb5b05.png)

6. **Add Event Button** on which you can click in order to add a new event to the application. The following window will appear:

(After you fill in all the details regarding the event, click on "Add Event" and the new event will be added to the app).

![addevent](https://user-images.githubusercontent.com/48453930/84384740-1a9d2700-abf7-11ea-96e6-13779cc91076.png)

7. **Remove Events Button** on which you can click after selecting one or more of your events from the Main Organizer Event Panel (Ctrl+click to select more than one) and the selected event(s) will be removed from the application.

8. **View Sold Tickets Button** on which you can click in order to display all the tickets you have sold currently. The following window will appear:

![viewsoldtickets](https://user-images.githubusercontent.com/48453930/84384664-f93c3b00-abf6-11ea-8b99-16d98ceda727.png)

You can filter through the tickets by writing a keyword in the "Search Ticket" textbox. The app will only display tickets that contain the keyword in any of their fields.

9. **Update Account Button** on which you can click to update your account information. The following window will appear:

![updateorganizer](https://user-images.githubusercontent.com/48453930/84384651-f3def080-abf6-11ea-9996-95943f319128.png)

You can change your information and the click on "Update Account" or just click on "Delete Account" and your client account will be permanently deleted.

10. **Logout Button** on which you can click in order to be logged out of your organizer account and redirected to the main window.

