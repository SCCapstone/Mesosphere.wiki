# Requirements


# Proof-of-Concept (PoC)

List of PoCs:
1. A central accessible database must be available on firebase (aka CAB)
      > 1.1 CAB must store MiDs and post IDs, as well as username and passphrase
2. User must be able to create an account
      > 2.1 Phone generates an ID, then pushes to CAB, tied to the account.

      > 2.2 User account info is stored locally, fetched via MiD.
3. User be able to log in via an username and a passphrase, checked by CAB
      > 3.1 CAB returns an MiD if correct, and a local check assures that said MiD is present on the local device.

      > 3.2 CAB also returns an array of posts IDs, which are also checked locally.
4. Users must be able to specify a bio, visible on their profile page publicly.
5. Users must be able to check other user's account via MiD and the CAB
6. Users must be able to add other users to their "network" from the user screen
      > 6.1 User network are likely stored locally via an account-tied variable.
7. Users must be able to see which users are on their network
8. Users must be able to remove other users from their network
9. Users must be able to fill out text and submit a new post to the network
10. Users must be able to attach an image to a post via a pointer to the user's photo library.
11. Users must be able to view posts made by others on their network
12. Users must be able to access user pages through posts.
13. Posts must have a "score" variable tied to them
14. Users must be able to increment or decrement the score by 1
15. Post data must be stored via a post data structure on each local machine
16. Posts are issued a unique post ID (issued by CAB)
17. Posts are fetched via post ID to CAB, which fetches and forwards the post destination
18. Users are able to see which data is stored on their own device
19. Users are able to remove data from their local storage > 