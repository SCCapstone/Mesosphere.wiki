### Libraries and Frameworks

Our project will be using the following:

* React
* React Native
* Firebase
* firebase NPM package
* AsyncStorage

Our project will use NPM for package management and Expo as a general framework for testing, visualization, and building.  
React/React Native will be our main library for content delivery.
Firebase will host some essential user data and an array of post ids and will work as a "middle man" for P2P connections.  
firebase NPM package will be our interface between the javascript app and firebase DB.  
AsyncStorage will manage local storage.

***

### Assigned Roles
| Adam        |Carleigh     |Cole       | Divine | Kevin |
| ----------- | ----------- |-----------|--------|-------|
| Database management. [[1]](https://github.com/SCCapstone/Mesosphere/issues/30)     | Post creation and access. [[4]](https://github.com/SCCapstone/Mesosphere/issues/33) [[5]](https://github.com/SCCapstone/Mesosphere/issues/34)        |     Peer-to-peer data flow. [[7]](https://github.com/SCCapstone/Mesosphere/issues/36) <br/> Local data management. [[6]](https://github.com/SCCapstone/Mesosphere/issues/35)   | Social functionality. [[3]](https://github.com/SCCapstone/Mesosphere/issues/32)|    User login and authentication. [[2]](https://github.com/SCCapstone/Mesosphere/issues/31)|

***

### Release
Expo allows our ReactJS codebase to be built as .apk and .ipa files for use on Android and iOS platforms respectively. 

The main means of testing the application will be emulating Android and running the .apk file. Expo runs the codebase in the web browser, while Android emulators, such as Bluestacks, and our collective personal devices will serve as testing environments for the application.

***

### Model

![](https://user-images.githubusercontent.com/18597672/137610698-3de11ab6-20d3-44eb-aac5-3d9968d0477c.png)

The App class will serve as a wrapper and 'driver' for the entire application, mainly making function calls to ScreenGenerator to render components on screen dependent on application state. 

The ScreenGenerator class will contain the bulk, if not all, of user interactivity and code pertaining to how the screen is drawn, and which actions can be taken from each one. User state and local data are set and manipulated as well.

The User class encapsulates user characteristics (username, ID, posts, etc.) alongside functionality (up-vote, down-vote, make a post, etc.), of which can be accessed and rendered into React components.

The Post class aggregates post characteristics (content, file, score, etc.) to also be rendered into React components.

The Utility class acts as the backbone of the application in authenticating users, accessing the database, generating unique information, and coordinating network activity. 


***

### Database

Our app will maintain the state in memory as all data storage is done on-device.

Subject to change, our database will likely be structured with a large table consisting of five columns:
| Username    |Passphrase   |MiD        | Network | Posts |
| ----------- | ----------- |-----------|---------|-------|
| A public alias for the users to log in with.  Not unique. | A passphrase, stored in a hashed format for security.  Checked with the username. | A unique integer value for each account, this field acts as our primary key. | An array of other MiDs that serves as this user's network. | An array of Post IDs (also unique) that serves as this user's post history. |

At this time, this covers all the data we intend to store in the Firebase DB, mostly relying on local storage for other data.  This is obviously an early concept, and subject to change.  For common queries, I'm going to use SQL because that's what I'm familiar with, but firebase has its own API, so the below code probably won't appear in our source. It's just for demonstration.

Common queries:
* Compare hashed passphrase for username
> SELECT Username FROM Users WHERE Passphrase LIKE \<HashedPassphrase\>;
* Get MiD of specified user
> SELECT MiD FROM Users WHERE Username LIKE \<Username\>;
* Get Post array for a specific user's network
> SELECT Posts FROM Users WHERE MiD IN (SELECT MiD FROM Users WHERE CONTAINS(Network, '\<MiD\>,');

The above query & subquery combo is a model for getting all posts of users in one's network (where '\<MiD\>,' represents said (source/root) user and a comma, to guarantee that it's an actual instance of the MiD and not a repetition in a different one.  This relies on a reciprocal network structure: If I'm in your network, you must be in mine.

***

### Views
#### User Views

#### Network Views
Of the three Network "screens" available, only post view will be available in the Proof-of-Concept demo.
![image](https://user-images.githubusercontent.com/55566622/134437699-9ccb4509-fc91-4946-964a-f819e774f469.png)  
This view consists of a scrollable list of individual, interactive elements (posts).  Posts will be loaded (ideally in chronological order) and displayed as they are fetched, likely up to a sensible limit (say, 20) to manage storage effectively.  Since this is a scrollable list, they will all be rendered at once.  
**Posts** are likely rendered by an internal method for the post object, displaying the text content and an interactable scoring component (toRender()).  They are individual views, rendered together.   
**Searching** may be cut for Proof-of-Concept demo, but would function as a text field made by the renderPosts() method (via ScreenGenerator), and would index the usernames that are in the current list of rendered-posts, and then, upon submissions, likely call a private method (say, getPosts(searchedUsername)) to limit results to only matching usernames.  
Similarly, the **bottom bar** should be a common element, either guaranteed by the ScreenGenerator or the Main App.js itself.  This is likely only a bit of style and navigation buttons.

#### Friend Views

#### Post Views


