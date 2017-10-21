## Habits/Habit Event Use Cases


| UC 01.01 | |
| --- | --- |
| Use Case Name | AddHabit |
| Participating Actors | habit participant |
| Goal | User can add a new habit |
| Trigger | User presses the Add button |
| Precondition | Viewing Habit list |
| Postcondition | Habit is added to Habit list |
| Basic Flow 1 | User presses 'New' button |
| 2 | Switch to 'NewHabit' activity |
| 3 | System prompts for Habit title, reason, date to start, days active |
| 4 | User presses done/finish |
| 5 | System adds new Habit to backend/elastic search |
| 6 | Return to List Habit Activity |
| Exceptions  4a | If a habit with that title for that user already exists |
| 4a.1 | System displays error |
| 4a.2 | System returns to step 4 | 
| 4b | Habit title more than 20 characters |
| 4b.1 | System displays error for the title |
| 4b.2 | System returns to step 4 |
| 4c | Habit reason is more than 30 characters |
| 4c.1 | System displays error for reason |
| 4c.2 | System returns to step 4 | 
| 5 | No network connection / no server connection |
| 5.1 | Display error to user "Can not add a Habit Type while offline" |
| 5.2 | Return to step 3 |
| Related User stories | US 01.01.01 <br/> US 01.02.01 <br/> US 01.06.01 |




| UC 01.02 | |
| --- | --- |
| Use Case Name | EditHabit |
| Participating Actors | habit participant |
| Goal | User can edit an existing habit |
| Trigger | User presses the edit button |
| Precondition | Viewing a Habit |
| Postcondition | Habit and its habit events are updated with any changes |
| Basic Flow 1 | User presses 'edit' button |
| 2 | Switch to 'EditHabit' activity |
| 3 | System prompts for Habit title, reason, date to start, days active |
| 4 | User presses done/finish |
| 5 | System modifies Habit in backend/elastic search |
| 6 | Return to List Habit Activity |
| Exceptions  4a | If a habit with that title for that user already exists |
| 4a.1 | System displays error "A habit with that name already exists" |
| 4a.2 | System returns to step 4 | 
| 4b | Habit title more than 20 characters |
| 4b.1 | System displays error "Title can not be longer than 20 characters" |
| 4b.2 | System returns to step 4 |
| 4c | Habit reason is more than 30 characters |
| 4c.1 | System displays error "Reason can not be more than 30 characters" |
| 4c.2 | System returns to step 4 | 
| 5 | No network connection / no server connection |
| 5.1 | Display error to user "Can not edit a Habit Type while offline" |
| 5.2 | Return to step 3 |
| Related User stories | US 01.01.01 <br/> US 01.02.01 <br/> US 01.04.01 <br/> US 01.06.01 |



| UC 01.03 | |
| --- | --- |
| Use Case Name | DeleteHabit |
| Participating Actors | habit participant |
| Goal | User can delete an existing habit |
| Trigger | User presses the delete button |
| Precondition | Editing a habit |
| Postcondition | Related habit events also deleted |
| Basic Flow 1 | User presses 'delete' button |
| 2 | System prompts for confirmation |
| 3 | System removes Habit from backend/elastic search |
| 4 | Return to List Habit Activity |
| Exceptions 4 | No network connection / no server connection |
| 5.1 | Display error to user "Can not delete a Habit Type while offline" |
| 5.2 | Return to step 1 |
| Related User stories | US 01.05.01 |


| UC 01.04 | |
| --- | --- |
| Use Case Name | ViewHabit |
| Participating Actors | habit participant |
| Goal | User can view their habit details and habit event history |
| Trigger | User selects a habit from the ViewHabitList activity |
| Precondition | User logged in, habit selected |
| Postcondition | Display habit details |
| Related User stories | US 01.03.01 |



| UC 01.05 | |
| --- | --- |
| Use Case Name | ViewHabitList |
| Participating Actors | habit participant |
| Goal | User can view their current habits |
| Trigger | User selects HabitList from main screen |
| Precondition | User logged in |
| Related User stories | US 01.03.01 <br/> US 01.07.01 <br/> US 01.08.01 <br/>  |



| UC 01.06 | |
| --- | --- |
| Use Case Name | AddHabitEvent |
| Participating Actors | habit participant |
| Goal | User can add an event where they completed one of their Habits |
| Trigger | click add button |
| Precondition | User logged in |
| Postcondition | Habit status is displayed in main activity |
| Basic Flow 1 | User presses 'AddEvent' button |
| 2 | Switch to 'AddEvent' activity |
| 3 | System prompts for three optional fields: comment, photograph, geolocation |
| 4 | User presses done/finish |
| 5 | System adds new event to backend/elastic search |
| 6 | Return to habit view |
| Exceptions  4 | Comment is more than 20 characters |
| 4.1 | Display error under comment field |
| 4.2 | return to step 3 |
| 5 | No network connection |
| 5.1 | Save event locally, make note of addition, and sync changes when connection re-established |
| Related User stories | US 02.01.01 <br/> US 02.02.01 <br/> US 02.03.01 <br/> US 06.01.01 <br/> US 07.01.01|
 



| UC 01.07 | |
| --- | --- |
| Use Case Name | ViewHabitEvent |
| Participating Actors | habit participant |
| Goal | User can view all of the details of a habit event |
| Trigger | Click on habit event in event list |
| Precondition | Viewing HabitEvent list |
| Basic Flow 1 | User selects one of the habit events |
| 2 | Switch to ViewHabitEvent activity |
| Related User stories | US 02.01.01 <br/> US 02.02.01 <br/> US 02.03.01 <br/> US 02.04.01 <br/> US 06.01.01  |



| UC 01.08 | |
| --- | --- |
| Use Case Name | EditHabitEvent |
| Participating Actors | habit participant |
| Goal | User can modify an existing habit event |
| Trigger | edit button pressed |
| Precondition | Viewing list of habit events for a specific habit |
| Postcondition | Habit event is updated |
| Basic Flow 1 | User presses 'Edit' button |
| 2 | Switch to EditEvent activity |
| 3 | System prompts for three optional fields: comment, photograph, geolocation |
| 4 | User presses done/finish |
| 5 | System modifies the event in backend/elastic search |
| 6 | Return to habit view |
| Exceptions  4 | Comment is more than 20 characters |
| 4.1 | Display error under comment field |
| 4.2 | return to step 3 |
| 5 | No network connection |
| 5.1 | Save event locally, and make note to sync when network connection re-established|
| Related User stories | US 02.01.01 <br/> US 02.02.01 <br/> US 02.03.01 <br/> US 02.05.01 <br/> US 06.01.01 <br/> US 07.01.01|
 

| UC 01.09 | |
| --- | --- |
| Use Case Name | DeleteHabitEvent |
| Participating Actors | habit participant |
| Goal | User can delete an existing habit event |
| Trigger | User presses the delete button |
| Precondition | Editing a habit event |
| Postcondition | Habit event removed from habit history |
| Basic Flow 1 | User presses 'delete' button |
| 3 | System prompts for confirmation |
| 4 | System removes habit event from backend/elastic search |
| 5 | Return to HabitView Activity |
| Exceptions 4 | No network connection |
| 4.1 | Make note of the deletion, and sync changes when network connection restored |
| Related User stories | US 02.06.01 <br/> US 07.01.01 |

| UC 01.10 ||
| --- | --- |
| Use Case Name | ViewHabitHistory |
| Participating Actors | habit participant |
| Goal | View habit history sorted in reverse chronological order |
| Trigger | press view  |
| Basic Flow 1 | User selects options to filter by |
| 2 | User optionally selects type of habit from a dropdown |
| 3 | User optionally enters a keyword that the habit event must contain |
| 4 | System displays list of habit events that match the habit type selected in step 2, and keyword in step 3 |
| Related User stories | 04.01.01 <br/> 04.02.01 <br/> 04.03.01 |




| UC 01.11 | |
| --- | --- |
| Use Case Name | PhotoStorage |
| Participating Actors | system administrator |
| Goal | Photo storage is less than 64kB |
| Trigger | User attaches picture to habit event |
| Precondition | User adding/editing a habit event |
| Postcondition | photo stored |
| Basic Flow 1 | User creates/saves the habit event |
| 2 | If the photo is too large, resize it to 64kB |
| 3 | Save image to backend |
| Related User stories | US 02.07.01 <br/> US 02.03.01 <br/> US 02.05.01 |
