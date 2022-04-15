# Requirements  

NOTE: ~~struckthrough~~ requirements are those which went unfulfilled or had to be dropped from the project as the scope narrowed.

1. User must be able to log in.  
    1. User must be able to log in with a username and passphrase.  
    1. User accounts must be tied to a unique Mesosphere ™️ ID.  
2. Users must be able to modify [personal data.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-data)  
    ~~1. Users must be able to upload an image for a profile picture.~~  
3. Users must be able to [add other users to their network](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#add-new-friend) via mutual acceptance.  
    1. Users must be able to view [their friends' profiles.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-profile)  
        ~~1. Users are able to see others' status (online/offline).~~   
    1. Users must be able to [view friends' posts.](https://github.com/SCCapstone/Mesosphere/wiki/Network-Screens#network-screen---post-view)  
    ~~1. Users must be able to [direct message other users.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#direct-messaging)~~  
    1. Users must be able to remove ~~or remove other users.~~  
    ~~1. Users must be able to [modify node visibility.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#node-settings)~~  
        ~~1. Users must be able to choose if they can be added by mutual friends.~~  
4. Users must be able to [post to the network.](https://github.com/SCCapstone/Mesosphere/wiki/Post-Screens#post-to-network)  
    1. Users must be able to specify a text post in plaintext.  
    ~~1. Users must be able to add an image to a post.~~  
    ~~1. Users must be able to choose which circles the post is visible to.~~  
    1. Users must be able to remove posts from the network.  
       1. Removing a post also removes all local data pertaining to the post.  

    1. Posts should trigger a Notification on the network's connected devices.

5. Users must be able to [engage with posts.](https://github.com/SCCapstone/Mesosphere/wiki/Network-Screens#network-screen---expanded-post-view)  
    ~~1. Users must be able to comment on other posts.~~  
    ~~1. Users must be able to view and reply to other comments on posts.~~  
    1. Users must be able to react to posts (via likes ~~or emojis~~).  
6. Users must be able to manage [their personal storage.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-data)  
    ~~1. All data users create must remain on their own local device.~~  
    1. Users must be able to remove data on their device at any time.  
        1. Deleting data pertaining to a post will also delete the post.  
~~7. Dataflow must be strictly Peer-to-Peer.~~  
    1. Likely through a firebase database.  
    ~~1. Central node idea - issues IDs and connects nodes.~~  
8. User can navigate via a persistent bottom menu.  

# Proof-of-Concept (PoC)
Proof of Concepts issues are listed here (and numbered) for ease of access.

1. [#30](https://github.com/SCCapstone/Mesosphere/issues/30) Firebase DB.
    1. Firebase database exists, holding at least four columns of data.  
    1. Each account (MiD) should have an associated array of Post IDs (Posts from that user) and MiDs (users in that user's network).  
    1. Database can be written to and read from by the client applications.  

2. [#31](https://github.com/SCCapstone/Mesosphere/issues/31) Login Features  
    1. User lands on a login screen. If username/password combo is recognized (checked by firebase), move to the account page.  
    1. If not recognized, create a new account, specifying name, username, password, and bio.  
    1. Upon creation, the phone interfaces with firebase to generate a unique ID and associate it with the account.  
    1. User account info, save username, password, MiD, and Post ID array, is stored locally.   

3. [#32](https://github.com/SCCapstone/Mesosphere/issues/32) Manage Friends.  
    1. Users are able to view other's accounts through MesosphereID matching.  
    1. Users are able to add friends to their network through the account page.  
    1. Network data is stored locally and associated with the user account.  
    1. Users can view a list of their friends on a separate page.  
    1. Users can remove friends from their network from the account screen.  

4. [#33](https://github.com/SCCapstone/Mesosphere/issues/33) Post to Network.  
    1.  Posts consist of plaintext and an optional image component.  
    1. Users must be able to attach an image to a post via a pointer to the user's photo library. (this may be out of PoC scope).  
    1. Posts generate a unique Post ID after checking with firebase.  
    1. Posts have an associated "score" variable for interactivity.  
    1. Post data is stored locally.  

5. [#34](https://github.com/SCCapstone/Mesosphere/issues/34) View Posts.  
    1. Posts are fetched via an ID and firebase.  
    1. Users must be able to increment or decrement post score by 1.  

6. [#35](https://github.com/SCCapstone/Mesosphere/issues/35) Manage Local Data.  
    1. Users are able to view local storage from a button on their own profile.
    1. Users are able to remove data from their local device
    1. Removing a post or user corresponds to the post or user being removed from the network (or, the local device should handle getting a null return when fetching a known post or mesosphere id)

7. [#36](https://github.com/SCCapstone/Mesosphere/issues/36) P2P Data Flow.  
8. [#9](https://github.com/SCCapstone/Mesosphere/issues/9) Publish!