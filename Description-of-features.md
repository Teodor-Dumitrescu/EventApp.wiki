### Note: 

The application responds really slowly to user interactions (ex: clicks), and that is because the database is hosted on a remote server in USA. We have another version which uses a local database, but the user needs to start the database server on his own PC before running the application, and the changes that he makes to the database, by using features of the application, won't be reflected on other peoples copies of the application.

### 1. Features available while not logged in (right after starting the app):
**1.1**  **See all events**. In the middle of the window, there is a list with all the events currently registered in the app. For each event, the following information is listed, on one line: ID of the event, name of the event, the day it takes place, the price for one ticket. If the user clicks on one event, a detailed list of characteristics of the event will be displayed on the right side of the window, including: number of available tickets, name of the organizer, (the previous details), the city, country and street where the event is being held, the phone number of the organizer, the type of the event (music/sport/cultural) and some details related to the event type (ex: for a musical event, the genre and formation are listed).

**1.2**  **Filter events**. On the left side of the window, there is a search panel. It is used in order to filter the events shown in the middle of the window. You can:
- Write anything in the "Search Event" box, and only the events containing what you wrote in any of their fields (name, city, organizer, country etc.) will be displayed. You don't have to click any other button.
- Use any combination of the other filters: the 5 with check boxes, to display only events of one(or more) particular type(s), the 'Organizer' and 'City' boxes, to display only events with a particular organizer/city, the "Starting price" box, to display only events over a chosen price. After you select all the filters you want, you can click on "Show Events" to apply the filters to the list of events show in the middle of the window. "Reset filters" sets all filters to their default value.

**1.3**  **Create a new client account** by clicking on "New client account" button (top right of the window). A new window titled "Create Client Account" will be displayed (the main application window does not go away). You can fill all the boxes with details regarding the new client account (no box can be left empty) and then click on "Create Client Account" and the new client account will be added to the database.

**1.4**  **Create a new organizer account** by clicking on "New organizer account" button (top right of the window). A new window titled "Create Organizer Account" will be displayed (the main application window does not go away). You can fill all the boxes with details regarding the new organizer account (no box can be left empty) and then click on "Create Organizer Account" and the new organizer account will be added to the database.

**1.5**  **Login as client** by filling the username and password boxes (top middle of the window) with the correct username and password of a client stored into the database and clicking on "Login as client" (top right of the window).

**1.6**  **Login as organizer** by filling the username and password boxes (top middle of the window) with the correct username and password of an organizer stored into the database and clicking on "Login as organizer" (top right of the window).

### 2. Features available while logged in as a client:
**1.1** Same as above.

**1.2** Same as above.

**2.1**  **Buy a ticket** by clicking on any event in the list displayed in the middle panel of the window (you can filter them before) and then clicking on the button "Buy Ticket". The ticket will be added in your inventory (you can see your inventory with the next feature). If you click on "Buy Ticket" without selecting any event, a red error message saying "Choose a ticket !" will be displayed in the top middle side of the window. Similarly, if try to buy a ticket for a sold out event (the event information is written in red and there's a "SOLD OUT" message next to "Available tickets:"), an error message will be displayed: "This event has no available tickets" in the same side of the window as above.

**2.2** **View your tickets** by clicking on the button saying "View Tickets" (top right of the window). A new window titled "Tickets" will be displayed, listing information for each ticket you own, including an ID, a code, the date of the event and the price of the ticket. More information is displayed on the right side of this window if you click on a ticket. There is a search box in the top right side of this window. You can use it in order to filter the tickets displayed by a keyword (contained in any of their fields). You can click on the button saying "Show Tickets" (top left side of this window) and all your tickets will be displayed (the filter ignored) and no ticket will be selected.

**2.3** **Cancel one of your tickets**. In the "Tickets" window (launched by clicking on "View Tickets" as above), you can click on any of your tickets and then click on the button saying "Cancel Ticket". You will no longer own that ticket and the available tickets count for that event will be increased by 1.

**2.4** **Update your account information** by clicking on the button saying "Update account" in the top right side of the main window. A new window titled "Update Client Account" will appear. There you can change any information about your client account, except the username, and then click on "Update Account" and your information will be updated in the database.

**2.5** **Delete your client account** by clicking on the button saying "Update account" in the top right side of the main window. A new window titled "Update Client Account" will appear. There you can click on "Delete Account" and your account will be deleted from the database, you will be redirected to the main application window (logged out) and a message will notify you that your account has been successfully removed from the database. Obviously, you won't be able to log in with the same credentials.

**2.6** **Log out from your client account** by clicking on the button saying "Logout" (top right of the main window). You will be logged out of your account and redirected to the main application window, but your credentials will still be filled in and you can log in by clicking on "Login as client".

### 3. Features available while logged in as an organizer:

**3.1** **See all events organized by yourself**, in the middle side of the window. Same as 1.1 but only the events organized by yourself are displayed.

**3.2** **Filter events**. On the left side of the window, there is a search panel. It is used in order to filter the events shown in the middle of the window. You can:
- Write anything in the "Search Event" box, and only the events containing what you wrote in any of their fields (name, city, organizer, country etc.) will be displayed. You don't have to click any other button.
- Check any (or more) of the 3 box filters (Music, Sport, Cultural) and then click on "Show Events" and only events of the type selected will be shown.

**3.3** **Update one of your events** by selecting one event from your event list (click on it) and then clicking on the button saying "Update Event" (left side of the window). A new window titled "Update Event" will appear and it will let you change any detail about the event. After you are done, click on "Update" and the information regarding the event will be updated into the database. You cannot leave any field empty.

**3.4** **Add a new event** by clicking on the button saying "Add Event" (left side of the window). A new window titled "Add Event" will appear and it will let you fill in all the details regarding the event to be added. After choosing the type of the event (Music, Sport, Cultural), new fields related to the selected type will be displayed. All fields must not be empty. After you fill in all details, click on "Add Event" in this new window and the event will be added to the database and all clients will be able to buy tickets to it. 

**3.5** **Delete one or some of your events** by selecting them from the list displayed in the middle of the window (Ctrl+click to select more than one) and then click on the button saying "Remove events" (left side of the window). The events will be removed from the database, but the clients who bought tickets for them will still have their tickets.

**3.6** **View the tickets you have sold** by clicking on the button saying "View Sold Tickets" in the top right side of the window. A new window titled "Tickets" will be displayed, containing a list of all the tickets you have sold for all the events you own. Information about each ticket is shown on one line, including the ID, a code, the price and the event type. If you click on one ticket, additional details will be shown on the right side of the window, including the name of the event, the name of the organizer (you), the number of the seat, the date that the event takes place and the city where the event is being held. You can also use the search box to filter the tickets by a keyword (which can be found in any of their fields). Tickets bought for events that you have removed are still displayed.

**3.7** **Update your account information** by clicking on the button saying "Update account" in the top right side of the main window. A new window titled "Update Organizer Account" will appear. There you can change any information about your organizer account, except the username, and then click on "Update Account" and your information will be updated in the database.

**3.8** **Delete your organizer account** by clicking on the button saying "Update account" in the top right side of the main window. A new window titled "Update Organizer Account" will appear. There you can click on "Delete Account" and your account will be deleted from the database, you will be redirected to the main application window (logged out) and a message will notify you that your account has been successfully removed from the database. Obviously, you won't be able to log in with the same credentials. Your events will also be removed from the database.

**3.9** **Log out from your organizer account** by clicking on the button saying "Logout" (top right of the main window). You will be logged out of your account and redirected to the main application window, but your credentials will still be filled in and you can log in by clicking on "Login as organizer".