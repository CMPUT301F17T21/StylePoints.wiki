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
| Use Case Name | AddHabitType |
| Participating Actors |   |
| Goal | User can add a new type (category?) of habit |
| Trigger | User presses the Add button |
| Precondition | User logged in |
| Postcondition | User can choose their added HabitType when creating a new HabitEvent |
| Basic Flow 1 | User presses 'Add' button |
| 2 | Switch to 'Add' activity |
| 3 | Select 'HabitType' as what we are adding |
| 4 | System prompts for HabitType name |
| 5 | User presses done/finish |
| 6 | System adds new HabitType to elastic search |
| 7 | Return to main activity |
| Exceptions  6 | If that HabitType already exists |
| 6.1 | System displays error |
| 6.2 | System returns to step 4 | 
| Related User stories | US 01.01.01 |


| Use case reference number... | |
| --- | --- |
| Use Case Name | AddHabit |
| Participating Actors |   |
| Goal | User can add a new habit for the System to track|
| Trigger | User presses the Add button |
| Precondition | User logged in |
| Postcondition | Habit status is displayed in main activity |
| Basic Flow 1 | User presses 'Add' button |
| 2 | Switch to 'Add' activity |
| 3 | Select 'Habit' as what we are adding |
| 4 | System prompts for Habit title, reason, date to start, days to be active, (optional) comment, (optional) photograph,  (optional) geolocation |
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
| Related User stories | US 01.01.01<br/>US 01.02.01<br/>US 01.06.01<br/>US 02.02.01 <br/>US 02.03.01 <br/>US 06.01.01  |
 


| Use case reference number... | |
| --- | --- |
| Use Case Name | ViewHabitList |
| Participating Actors |   |
| Goal | User can view their current habits, with a status indicator on each, sorted by when they are due |
| Trigger | Login/Main app view (open app from cold start) |
| Precondition | User logged in |
| Related User stories | US 01.03.01 <br/> US 01.07.01 <br/> US 01.08.01 <br/>  |

