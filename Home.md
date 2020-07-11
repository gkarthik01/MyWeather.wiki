Language : **Java**

## Architecture
* MVVM with LiveData for View Bindings 
* RxJava2 for all IO operations from ViewModel
* Dependency Injection is done with Dagger2
* Data is saved after a network call saved in Room database whenever further accessed
* Unit testing with Junit4, Mockito

## App
* User is presented with screen with EditText, 2 buttons
* When user enters query to search for city and presses submit button 
* search is performed and results are returned to user in next screen
* Input can only be alphabets submit button remains disabled until a valid input
* When user taps Use My Location button a modal is presented asking or location permission if not provided already
* Results returned are based on user's location and presented in next screen
* When user selects a city from list then weather for next 5 days is shown in next screen
