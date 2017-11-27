## Architecture
Based of [Google's architecture guidelines](https://developer.android.com/topic/libraries/architecture/index.html)

![](https://developer.android.com/topic/libraries/architecture/images/final-architecture.png)

Other useful guides: 

* https://guides.codepath.com/android
* https://medium.com/google-developers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54
* https://developer.android.com/training/index.html
* https://developer.android.com/topic/libraries/support-library/features.html#app-components
* https://medium.com/@marco_cattaneo/integrate-dagger-2-with-room-persistence-library-in-few-lines-abf48328eaeb
* http://www.zoftino.com/android-livedata-examples

### Backend
Two classes of data in our app:

* Data that must persist offline (local users `Habits`, and local users `HabitEvents`)
* Data that changes often, and is only stored remotely in ElasticSearch (followers, other users `Habits`, other users `HabitEvents`)

Use the Repository abstraction to abstract where the data is coming from. For our data that must persist offline, use the `Room` library to manage an SQLite database, with this database being the "source of truth". I think we can get around syncronization problems by assuming that there is one user account for each device. This means that someone can not switch devices and login to their account, they must use their original device. This way we only use ElasticSearch as a "backup" of our local database, and so that other people can see our events. The only syncing we have to do is push changes from local to remote (except on first app start we check to see if we should reload their previous data).

For interacting with ElasticSearch I think we should use the `Retrofit` library as recommended by Google.

#### Tutorials:
* https://codelabs.developers.google.com/codelabs/build-app-with-arch-components/index.html#0
* https://medium.com/google-developers/viewmodels-a-simple-example-ed5ac416317e
* https://medium.com/@dpreussler/add-the-new-viewmodel-to-your-mvvm-36bfea86b159
* https://android.jlelse.eu/getting-started-with-room-persistence-library-8932276b4d8c
* https://proandroiddev.com/architecture-components-modelview-livedata-33d20bdcc4e9



#### Examples:
https://github.com/googlesamples/android-architecture-components
* I mostly reference the `BasicSample` app

https://github.com/googlesamples/android-architecture
* Mostly reference `todo-mvvm-live`


### User Interface (UI)
Based off Android example apps that use MVVM (model, view, viewmodel)

Android components used:

* [Fragment](https://developer.android.com/guide/components/fragments.html)
* [Activity](https://developer.android.com/reference/android/app/Activity.html)
* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata.html)
* [RecyclerView](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html)

Fragments are used to make modular interfaces, and can be used in multiple activities.
For examples, adding and editing a habit should probably use a fragment for data entry. This way if we add a new field in the future (like date to stop) then we only have to modify the UI in one place instead of two.

`RecyclerView` is a modern version of `ListView`, other things can be added inside of each list item like images, buttons, etc. 

`LiveData` is basically [lifecycle-aware](https://developer.android.com/topic/libraries/architecture/lifecycle.html) observable data. Basically it gives us methods for doing stuff when its data changes, while handling all of the difficult android stuff by itself. 

#### Tutorials:
* https://developer.android.com/training/basics/fragments/index.html
* https://codelabs.developers.google.com/codelabs/material-design-style/index.html


#### Examples:
