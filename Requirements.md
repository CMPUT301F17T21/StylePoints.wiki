# Use Cases
1. Add habit
1. View habit
1. Edit habit
1. Delete habit
1. View habits due today
1. View habit history in reverse chronological order
1. Ask to follow other user's habits
1. View habits of people we follow



| Use case reference number... | |
| --- | --- |
| Use Case Name | AddHabit |
| Participating Actors |   |
| Goal | User can add a new habit |
| Trigger | User presses the Add button |
| Precondition | User logged in |
| Postcondition |  |
| Basic Flow 1 | User presses 'Add' button |
| 2 | Switch to 'Add' activity |
| 3 | Select 'Habit' as what we are adding |
| 4 | System prompts for Habit title, reason, date to start, days active |
| 5 | User presses done/finish |
| 6 | System adds new Habit to backend/elastic search |
| 7 | Return to main activity |
| Exceptions  6a | If a habit with that title for that user already exists |
| 6a.1 | System displays error |
| 6a.2 | System returns to step 4 | 
| 6b | Habit title more than 20 characters |
| 6b.1 | System displays error for the title |
| 6b.2 | System returns to step 4 |
| 6c | Habit reason is more than 30 characters |
| 6c.1 | System displays error for reason |
| 6c.2 | System returns to step 4 | 
| Related User stories | US 01.01.01 <br/> US 01.02.01 <br/> US 01.06.01 |


| Use case reference number... | |
| --- | --- |
| Use Case Name | AddHabitEvent |
| Participating Actors | participant |
| Goal | User can add an event where they completed one of their Habits |
| Trigger | ...click on add event???.... |
| Precondition | User logged in |
| Postcondition | Habit status is displayed in main activity |
| Basic Flow 1 | User presses 'AddEvent' button |
| 2 | Switch to 'AddEvent' activity |
| 3 | System prompts for three optional fields: comment, photograph, geolocation |
| 4 | User presses done/finish |
| 5 | System adds new event to backend/elastic search |
| 6 | Return to ...habit view????... |
| Exceptions  4 | Comment is more than 20 characters |
| 4.1 | Display error under comment field |
| 4.2 | return to step 3 |
| Related User stories | US 02.01.01 <br/> US 02.02.01 <br/> US 02.03.01 <br/> US 06.01.01 |
 


| Use case reference number... | |
| --- | --- |
| Use Case Name | ViewHabitList |
| Participating Actors |   |
| Goal | User can view their current habits, with a status indicator on each, sorted by when they are due |
| Trigger | Login/Main app view (open app from cold start) |
| Precondition | User logged in |
| Related User stories | US 01.03.01 <br/> US 01.07.01 <br/> US 01.08.01 <br/>  |

