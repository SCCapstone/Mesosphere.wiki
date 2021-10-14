# Requirements  
1. User must be able to log in.  
    1. User must be able to log in with a username and passphrase.  
    1. User accounts must be tied to a unique Mesosphere ™️ ID.  
2. Users must be able to modify [personal data.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-data)  
    1. Users must be able to upload an image for a profile picture.  
3. Users must be able to [add other users to their network](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#add-new-friend) via mutual acceptance.  
    1. Users must be able to view [other user's profiles.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-profile)  
        1. Users are able to see others' status (online/offline).   
    1. Users must be able to [view others' posts.](https://github.com/SCCapstone/Mesosphere/wiki/Network-Screens#network-screen---post-view)  
    1. Users must be able to [direct message other users.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#direct-messaging)  
    1. Users must be able to block or remove other users.  
    1. Users must be able to [modify node visibility.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#node-settings)  
        1. Users must be able to choose if they can be added by mutual friends.  
4. Users must be able to [post to the network.](https://github.com/SCCapstone/Mesosphere/wiki/Post-Screens#post-to-network)  
    1. Users must be able to specify a text post in plaintext.  
    1. Users must be able to add an image to a post.  
    1. Users must be able to choose which circles the post is visible to.  
    1. Users must be able to remove posts from the network.  
       1. Removing a post also removes all local data pertaining to the post.  

    1. Posts should trigger a Notification on the network's connected devices.

5. Users must be able to [engage with posts.](https://github.com/SCCapstone/Mesosphere/wiki/Network-Screens#network-screen---expanded-post-view)  
    1. Users must be able to comment on other posts.  
    1. Users must be able to view and reply to other comments on posts.  
    1. Users must be able to react to posts (via likes or emojis).  
6. Users must be able to manage [their personal storage.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-data)  
    1. All data users create must remain on their own local device.  
    1. Users must be able to remove data on their device at any time.  
        1. Deleting data pertaining to a post will also delete the post.  
7. Dataflow must be strictly Peer-to-Peer.  
    1. Likely through a firebase database.  
    1. Central node idea - issues IDs and connects nodes.  
8. User can navigate via a persistent bottom menu.  

# Proof-of-Concept (PoC)
Proof of Concepts issues are listed here (and numbered) for ease of access.

1. [1.](https://github.com/SCCapstone/Mesosphere/issues/30) A central accessible database must be available on firebase (aka CAB).  
    1. CAB must store MiDs and post IDs, as well as username and passphrase.  
2. [2.](https://github.com/SCCapstone/Mesosphere/issues/31) User must be able to create an account.  
    1. Phone generates an ID, then pushes to CAB, tied to the account.  
    1. User account info is stored locally, fetched via MiD.  
3. [3.](https://github.com/SCCapstone/Mesosphere/issues/32) User be able to log in via an username and a passphrase, checked by CAB.  
    1. [3.1](https://github.com/SCCapstone/Mesosphere/issues/33) CAB also returns an array of posts IDs, which are also checked locally.  
    1. CAB returns an MiD if correct, and a local check assures that said MiD is present on the local device.  
4. Users must be able to specify a bio, visible on their [profile page publicly.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-screen) [4](https://github.com/SCCapstone/Mesosphere/issues/34)
5. [5.](https://github.com/SCCapstone/Mesosphere/issues/35) Users must be able to check [other user's account.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-profile) via MiD and the CAB  
6. [6.](https://github.com/SCCapstone/Mesosphere/issues/36) Users must be able to add other users to their "network" from [the user screen.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#add-new-friend)  
    1. User network are likely stored locally via an account-tied variable.  
7. [7.](https://github.com/SCCapstone/Mesosphere/issues/37) Users must be able to see which [users are on their network.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-list)  
8. [8.](https://github.com/SCCapstone/Mesosphere/issues/38) Users must be able to remove other [users from their network.](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-profile)  
9. [9.](https://github.com/SCCapstone/Mesosphere/issues/39) Users must be able to fill out text and submit a new [post to the network.](https://github.com/SCCapstone/Mesosphere/wiki/Post-Screens#post-to-network)
    1. Users must be able to attach an image to a post via a pointer to the user's photo library.  
    1. Posts must have a "score" variable tied to them.  
    1. Post data must be stored via a post data structure on each local machine.  
    1. Posts are issued a unique post ID (issued by CAB).  
10. [10.](https://github.com/SCCapstone/Mesosphere/issues/40) Users must be able to view posts made by others on [their network.](https://github.com/SCCapstone/Mesosphere/wiki/Network-Screens#network-screen---post-view)  
11. [11.](https://github.com/SCCapstone/Mesosphere/issues/41) Users must be able to expand post views for engagement.  
    1. Users must be able to increment or decrement the score by 1.  
    1. Posts are fetched via post ID to CAB, which fetches and forwards the post destination.  
    1. Users must be able to access [user pages](https://github.com/SCCapstone/Mesosphere/wiki/Friends-Screens#friends-profile) through posts.  
12. [12.](https://github.com/SCCapstone/Mesosphere/issues/42) Users are able to see which data is stored on [their own device.](https://github.com/SCCapstone/Mesosphere/wiki/User-Screens#user-data)  
13. [13.](https://github.com/SCCapstone/Mesosphere/issues/43) Users are able to remove data from their local storage.  
    1. Removal of a post corresponds with the post being removed from the network.  
14. [14.](https://github.com/SCCapstone/Mesosphere/issues/44) Post IDs are not recycled (nor are MiDs, FYI).  If an ID returns no data (e.g. post has been deleted locally,), the local device should handle the display.  
15. [15.](https://github.com/SCCapstone/Mesosphere/issues/45) P2P Data Flow.  
16. [16.](https://github.com/SCCapstone/Mesosphere/issues/9) Post app to iOS ideally! via Expo.  