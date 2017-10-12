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
| Use Case Name | AddNewHabitType |
| Participating Actors |   |
| Goal | User can add a new type of habit |
| Trigger | User presses the Add button |
| Precondition | |
| Postcondition | |
| Basic Flow 1 | User presses `Add` button |
| 2 | Switch to 'Add' user interface |
| 3 | System prompts for HabitType name, |
| 4 | User presses done/finish |
| 5 | System adds new HabitType to elastic search |
| 6 | Return to main activity |
| Exceptions  5 | If that HabitType already exists |
| 5.1 | System displays error |
| 5.2 | System returns to step 3 | 
