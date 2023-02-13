# User Class
Attributes:  
* -name: String
* -email: String
* -uid; String
* -photoUrl: uri
* -score: int  
  
Methods:  
* +User(name:String, email:String, uid:String, photo:uri):void
* +getName():String
* +setName(name:String):void
* +getEmail():String
* +setEmail(email:String):void
* +getPjotoUrl():uri
* +setPhotoUrl(ph:uri):void
* +getScore():int

### User
|Responsibilities | Collaborator |
| ------------- | ------------- |
|  Represent the player |   UserController |
| Login  / Registration |    Invitation    | 
| Use Camera to Scan QR codes on different locations | Friend|
|Mark specific locations on the map |Chat|
|Set & check the user profile|MapUtil|
|Check the overall score and current rank|Code|
|Send friends messages to chat|AuthUtil|
|Add / Delete friends|Rank |
|Walk on the map||
|Have a list of Owned codes||

# Chat Class
Attributes:  
* -messageList: ArrayList<Message>  
  
Methods:  
* +getChat(user1:User,
* user2:User):ArrayLisr<Message>
* +setChat(user1:User, user2:User):void
* +updateMessage(mess:Message):void

### Chat
|Responsibilities | Collaborator |
| ------------- | ------------- |
| Represent a chat between friends |User|
|Contains a list of Messages|ChatController|
|Chat can be owned by multiple users  |Message|
||Friend|


# Friend Class
Attribute:  
* -name: String
* -email: String
* -uid; String
* -photoUrl: uri
* -score: int 

Methods:  
* +Friend(user:User):void
* +setFriend(user:User):void
* +showFriend():ArrayList<String>
* +showFriendPhoto():uri
### Friend
|Responsibilities | Collaborator |
| ------------- | ------------- |
|  Represent the friends of a user|User|
|Contains biographic information similar to user class|FriendController|
|Contains chat history |Chat|

# Invitation Class
Attribute:  
* -Text: String
* -user1: User
* -user2: User

Methods:  
* +Invitation(user1:User, user2:User, text:String):void
* +updateInvitation(inv:Invitation, updateText: String):void
* +checkInvitations(user:User):ArrayList<Invitation>
### Invitation
|Responsibilities | Collaborator |
| ------------- | ------------- |
| When two users want to become friends, one of them must send an invitation|User|
|A string can be attached to the invitation|InvitationController|
|Able to check a list of sent invitations  | |

# Code Class
Attribute:  
* -hashCode: String
* -latitude: float
* -longitude: float
* -photo: uri

Methods:  
* +Code(hash:String, lat:float, lon:float, ph:uri)
* +getLocation(): ArrayList<float>
* +getHash():String
* +getPhoto():uri
* +setHash(h:String):void
* +setLat(lat:String):void
* +setLon(lon:String):void
* +setPhoto(ph:uri):void
### Code
|Responsibilities | Collaborator |
| ------------- | ------------- |
| Have QR codes |User|
|Have a Text description of the code|CodeController|
|Have  corresponding code picture(optional)||
|It can Be deleted after a scan||
|Generate auto-calculated score||
|Can be owned by multiple Users  ||

# Rank Class
Attribute:  
* -userList: ArrayList<User> 
Methods:  
* +Rank(range: String):void
* +getRank(range:String):rank
* +auto-update():void
### Rank
|Responsibilities | Collaborator |
| ------------- | ------------- |
| Create the rank of the top 200 players |User|
|Sort the top players |RankController |
|Update top players based on real-time score  | |

# Message Classes
Attribute:  
* -mid: String
* -time: DateTime 

Methods:  
### Message{abstract}
|Responsibilities | Collaborator |
| ------------- | ------------- |
| Abstract class to represent one message in a chat conversation |Chat |
| Include two subclasses TextMessage and LocationMessage | |
| Ability to share code information between users | |
| Ability to share location information | |
| Shows "Read" / "Unread" | |
| Stored in Chat class |   |

### TextMessage
Attribute:  
* -content: String  
  
Methods:
* +TextMessage(mid:String, time:DateTime, content:String

|Responsibilities | Collaborator |
| ------------- | ------------- |
| subclass of Message class, represent the Text message |Message |
| Contains a string to represent the message | |
| TextMessage can be shared between friends  | |

### LocationMessage
Attribute:  
* -locationCallback:LocationCallback
* -locationRequest:LocationRequest
* -currentLocation:Location
* -fusedLocationProviderClient: FusedLocationProviderClient

Methods:
* +setLocation(lat:float, lon:float):void
* +getLocation():Location
* +updateLocation(loc:Location):void

|Responsibilities | Collaborator |
| ------------- | ------------- |
| subclass of Message class, represent the Location message |Message|
|Contains a hashcode ||
|LocationMessage can be shared between friends  | |

# Utility Classes
## AuthUtil Class
Attribute:  
* -mAuth:FirebaseAuth
* -currentUser FirebaseUser
* -user:User

Methods:  
* +getUser():user
* +setUser(user:User):void
* +getmAuth():mAuth
* +setmAuth(mAuth:FirebaseAuth):void
### AuthUtil
|Responsibilities | Collaborator |
| ------------- | ------------- |
| User can log in |User |
| New User registration |DatabaseController |
| Enforce user to register using google email | |
| Enforce user to set name, photo URL, uid ||
|Avoid duplication in the account name, uid||
|User Login should use Google account||

## MapUtil Class
Attribute:  
* -gMap: GoogleMap
* -locationUtil:LocationUtil
* -sensor: Sensor
* -mapStleOptions:Style
Methods:  
* +getMap():void
* +setMap():void

### MapUtil
|Responsibilities | Collaborator |
| ------------- | ------------- |
|  Visual representation of game world |User|
| Integrated GoogleMap |LocationUtil |
| Shows players’ locations | |
| Shows QR codes locations | |
| Allows Users to move on the map | |

## LocationUtil Class
Attribute:  
* -locationCallback:LocationCallback
* -locationRequest:LocationRequest
* -currentLocation:Location
* -fusedLocationProviderClient: FusedLocationProviderClient
Methods:  
* +setLocation(lat:float, lon:float):void
* +getLocation():Location
* +updateLocation(loc:Location):void

### LocationUtil
|Responsibilities | Collaborator |
| ------------- | ------------- |
| Lock User’s current location |User|
|Shows the User’s marked location | MapUtil|
|Depicts the locations of QR codes  |   |


# Controller Classes

### DatabaseController
Attribute:  
*-connectionString: String  
  
Method:
* +connectDatabase(connectionString:String)
* +disconnect()

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with external Firebase |UserController|
| Manage database instance|InvitationController|
| collaborate with all other controllers to do database operations  |FriendController |
||CodeController|
||RankController|
||ChatController|
||AuthUtil|

### UserController
Method:
* +addUser(user:User):void
* +deleteUser(user:User):void
* +updateUser(user:User):void
* +getUser(uid:String):User

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with the User class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|

### InvitationController
Method:
* +addInvitation(inv:Invitation):void
* +updateInvitation(inv:Invitation):void
* +getInvitation(user:User):ArrayList<Invitation>

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with the Invitation class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|

### FriendController
Method:
* +addFriend(friend:Friend):void
* +deleteFriend(friend:Friend):void
* +updateFriend(friend:Friend):void
* +getFriend(user:User):ArrayList<Friend>

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with the Friend class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|

### ChatController
Method:
* +addChat(chat:Chat):void
* +deleteChat(chat:Chat):void
* +updateChat(chat:Chat):void
* +getChat(user1:User, user2:User):Chat

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with  Chat class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|

### CodeController
Method:
* +addCode(user:User):void
* +deleteCode(user:User):void
* +updateCode(user:User):void
* +getCode(hashCode;String):Code

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with Code class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|

### RankController
Method:
* +addRank(rank:Rank):void
* +deleteRank(range:String):void
* +updateRank(rank:Rank):void
* +getRank(range:String):Rank

|Responsibilities | Collaborator |
| ------------- | ------------- |
| Connect with the Rank class to achieve create, update, delete, and read operations in Firebase |User|
||DatabaseController|