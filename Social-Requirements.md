
| UC 03.01 | |
| --- | --- |
| Use Case Name | Social (Successful Followee-Follower Relation Establishment) |
| Participating Actors | Follower and Followee (both users with device) |
| Goal | Follower can track the habits and (most recent) events from followee |
| Trigger | User presses Social Feed button |
| Precondition | Follower and followee are online and can communicate; follower is logged in |
| Postcondition | Follower can monitor habit and event updates from followee |
| Basic Flow 1 | Follower presses Social Feed button, then Check Followee button, then New Followee button|
| 2 | Follower submit Follow Request Form with specified followee name and optional comment |
| 3 | Followee presses Social Feed button, then Check Follower button |
| 4 | Follower request is present in Follower Request ViewList|
| 5 | Followee presses Accept button for the specified follower request|
| 6 | Follower is notified that the specific request was accepted |
| 7 | Follower can monitor followee habits and events updates (through Social Feed Control) |
| Exception 3.1.1 | Network connection breakdown when Follower submits Follow Request Form|
| 3.1.2 | Display error on connection error |
| 3.1.3 | Go to step 2 |
| Exception 3.2.1 | Network connection breakdown when followee presses Accept button |
| 3.2.2 | Display error on connection error |
| 3.2.3 | Go to step 4 |
| Related User stories | US 05.01.01 - US 05.03.01|