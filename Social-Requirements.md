
| UC 03.01 | |
| --- | --- |
| Use Case Name | SendFollowRequest |
| Participating Actors | Follower, Followee (passive) |
| Goal | Follower submit a follow-request to the followee |
| Trigger | Follower presses New Followee button |
| Precondition | Follower and followee are online and can communicate; follower is logged in |
| Postcondition | Followee receives follower follow-request |
| Basic Flow 1 | Follower arrives at Follow Request Form activity |
| 2 | Follower enters the followee user name and an optional comment |
| 3 | Follower presses Submit button |
| 4 | Device returns to parent page (Followee Control activity) |
| Exception 3.01.01a | Connection breaks down between follower and followee during submission | 
| 3.01.02a | Display connection error |
| 3.01.03a | Go to step 2 |
| Exception 3.02.01b | Follow-requests to followee submitted more than once, or while permission is already granted | 
| 3.01.02b | Display request duplication error |
| 3.01.03b | Go to step 2 |
| Related User stories | US 05.01.01 |

| UC 03.02 | |
| --- | --- |
| Use Case Name | AcceptFollowerRequest |
| Participating Actors | Followee and Follower (passive) |
| Goal | Followee accepts follow-request |
| Trigger | Followee presses Check Follower button |
| Precondition | Follower and followee are online and can communicate; |
| Precondition2 | Followee is logged in; |
| Precondition3 | Follower have properly submitted a follow-request |
| Postcondition | Follower can monitor followee habit status and, for each habit, the most recent event |
| Postcondition2 | Follower can no longer submit further follow-request to the followee (until the follower permission is ceased) |
| Basic Flow 1 | Followee arrives at Follower Control activity |
| 2 | The specific follow-request is displayed |
| 3 | Followee presses Accept button |
| 4 | Follower is notified that the follow-request is accepted |
| Exception 03.02.01 | Connection breaks down between follower and followee when accepting follow-request | 
| 03.02.02 | Display connection error |
| 03.02.03 | Go to step 2 |
| Related User stories | US 05.02.01 |

| UC 03.03 | |
| --- | --- |
| Use Case Name | DenyFollowerRequest |
| Participating Actors | Followee and Follower (passive) |
| Goal | Followee accepts follow-request |
| Trigger | Followee presses Check Follower button |
| Precondition | Follower and followee are online and can communicate; |
| Precondition2 | Followee is logged in; |
| Precondition3 | Follower have properly submitted a follow-request |
| Postcondition | Follower is notified that its follow-request is rejected |
| Basic Flow 1 | Followee arrives at Follower Control activity |
| 2 | The specific follow-request is displayed |
| 3 | Followee presses Reject button |
| 4 | Follower is notified that the follow-request is rejected |
| Exception 03.03.01 | Connection breaks down between follower and followee when rejecting accepting follow-request | 
| 03.03.02 | Display error on connection error |
| 03.03.03 | Go to step 2 |
| Related User stories | |

| UC 03.04 | |
| --- | --- |
| Use Case Name | ViewFolloweeHabit |
| Participating Actors | User |
| Goal | View habit status of all followees |
| Trigger | User presses Feed Control button|
| Precondition | Followee is logged in; |
| Postcondition | Follower can view a list of followee activities, sorted by followee, then activity name|
| Basic Flow 1 | Followee arrives at Social Feed Control activity |
| 2 | Habit status of all followees can be found in the Habit List listview |
| Related User stories | US 05.03.01 |