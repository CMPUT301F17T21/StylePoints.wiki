| UC 04.01 | |
| --- | --- |
| Use Case Name | FolloweeGeolocation |
| Participating Actors | User |
| Goal | User can mark most recent followee events (for each habit) on a map, provided the event has a location attached |
| Trigger | User presses Map Events button on Social Feed Control activity |
| Precondition | User has an a list of followee events |
| Postcondition | All followee events (after filtering) are displayed by markers on a map |
| Basic Flow 1 | User is on Social Feed Control Activity |
| 2 | User presses the Map Events button |
| 3 | A map, with event markers, is generated under a default filter |
| 4 | The participant scope can be changed, such as select a specific followee, or all followee (with or without user) |
| 5 | The range of events (from current position) marked can be specified by a drop down list (currently None or 5 km) |
| Exception 4.01.01 | After filtering the event list contains no mappable events |
| 4.01.01a | Map regardless, and notify the user that no events exist given the specified filter |
| 4.01.02 | No GPS available for viewing events in 5km radius |
|| Display Error message "No GPS available, can not search nearby events without GPS"|
| Related User stories | US 06.01.01, US 06.03.01 - US 06.04.01 |

| UC 04.02 | |
| --- | --- |
| Use Case Name | SelfGeolocation |
| Participating Actors | User |
| Goal | Follower can mark events from user event history on a map|
| Trigger | User presses Map Events button on My Event History activity |
| Precondition | User has a event history |
| Postcondition | All events are displayed by markers on a map |
| Basic Flow 1 | User is on My Event History Activity |
| 2 | User presses the Map Events button |
| 3 | A map, with event markers, is generated |
| Exception 4.02.01 | After filtering the event list contains no events for mapping |
|  | Map regardless, and notify the user that no events exist given the specified filter |
| 4.02.02 | No GPS available |
|| Display error message "No GPS available", show default map location? |
| Related User stories | US 06.02.01 |