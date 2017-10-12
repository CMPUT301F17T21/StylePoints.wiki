| UC 04.01 | |
| --- | --- |
| Use Case Name | Geolocation (Followee Event Geolocation) |
| Participating Actors | Follower (User) |
| Goal | Follower can mark most recent followee events (for each habit) on a map|
| Trigger | User presses Map Events button on Social Feed Control activity |
| Precondition | Follower has an a list of followee event |
| Postcondition | All followee events (after filtering) are displayed by markers on a map |
| Basic Flow 1 | Follower is currently on Social Feed Control Activity |
| 2 | Follower presses the Map Events button |
| 3 | A map, with event markers, is generated under a default filter |
| 4 | The participant scope can be changed, such as select specific followee, all followee |
| 5 | The range of events marked can be specified by a drop down list ranging from 1 to 10 km |
| Exception 3.1.1 | After filtering the event list contains no events for mapping |
| 3.1.2 | Map regardless, and notify the follower that no events exist given the specified filter |
| Related User stories | US 06.01.01, US 06.03.01 - US 06.04.01 |