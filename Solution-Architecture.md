Here in this project, we used MVC based architecture in order to abstract the complexity of the app and to create a nice pattern of different modules. So, there are three main modules we can identify in the project.


![architecture-1](https://user-images.githubusercontent.com/73680106/155456460-395aec35-3586-4532-b111-defa39ed9c8c.png)


***
## MVC ARCHITECTURE
## MODEL

### Connect with SQLite
* Store received messages which are previously sent by other Contacts and other Groups
* Store messages sent by User which are successfully sent or failed.
* Retrieve data from the SQLite database

### Connect with Bluetooth API
* Turn on or off the Bluetooth
* Make this device visible for other application users 
* Take data about paired devices(scanning)
* Take data received from paired device 
* Send data to relevant devices
* Take information about Connection losses and connection establishments

### Connect with controller module
* Send data to the controller to display via the View module.
* Take data from the controller whenever the controller asks.

## VIEW
* Relevant data is displayed and events including user actions, etc. are absorbed using this module. Several classes for different android activities (interfaces) are held by the View module.

## CONTROLLER
* Integrate View and Model class instances
* Passing  the data from view to model and vice versa
* The controller responds to the user input and performs interactions on the data model objects
* The controller accepts the input, verifies it if necessary, and then sends it to the model.
* Choose what to do based on each event.

***

## TWO WAY CHAT
> In two way chat scenarios, an user should have paired the other user earlier. Then, either the other user is available or not at the moment, messages can be sent. When MODEL receives a message to send from the CONTROLLER, it immediately connects with the other user(paired user) via bluetooth, sends the message and disconnects. For the receiver’s end, it is immediately connected by the sender, receives the message and gets disconnected.
> Since there is a difficulty to keep multiple connections via bluetooth, we designed this in the above way rather than keeping the connection for a long time. So that, user can chat with multiple people at the same time.

## GROUP CHAT
> In group chats, any user can create group chats and the person creating the group will be the administrator. He can add people to the group. Also each group has an identical code for itself and the people who have the correct code can request to be a member. 
> Here also we used the same architecture we used in two way chats. Administrator connects with members back and forth, sends new messages to the member and receives new messages from him. The architecture we used here is more likely multi-threading. So, even though members don’t connect with each other continuously, it looks like it is continuously connected because of the speed administrator switches between members.
> For now, with this design, administrator being available is necessary to chat in groups and  we are working on it to give a smart solution.


***



### Control Flow
![Control Flow](https://user-images.githubusercontent.com/73680106/155455707-e997afc4-3c56-413d-9043-d12079afd706.png)



