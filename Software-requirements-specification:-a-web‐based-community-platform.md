# Software requirements specification: a web‐based community platform

Purpose of the web-based community platform
The system of the web-based community platform shall provide a user with a wide array of pre-defined tools and options for selection to construct a community centered around a user-defined topic.

Platform requirement
The system shall be a web-based application, accessible and operable exclusively through standard web browsers without the need for any specialized client-side software installation.

User interface design
The system shall present information to users in a feed-like format, enabling dynamic content streaming based on user preferences and interactions. 
Feed content will be categorizable and filterable through the use of tags.

Front/home page
For an unregistered/unlogged user, the front page shall present a selection of posts from the most active communities; this selection may include the most recent posts, most popular posts, and posts from communities geographically close to the location of this unregistered/unlogged user.
For a registered/logged-in users, the front page shall present the updates (recent activities) from the communities this user is subscribed to.

Registration
For a user to register, the system shall require an email, a name (or nickname), and a password.

Authentication
After registration, the system shall authenticate users by the email and password they provided during registration.

Types of users
Immediately upon registering with the system and before joining any community, all users shall be of type "user".
Moderators and community creators will additionally be of type "community moderator" and "community creator", respectively.
Upon joining a community, a user shall be of type "community member".

Creating a community

Visibility
When creating a community, the creator may make the community either public or private. If the community is private, all user posts shall be private.
If the community is public, a subscribed user who starts a post shall be able to select post visibility either as public or private.
All comments and reactions to a post whose visibility mode is private shall also be private.

Communication

Subscribing to communities

Subscription to private communities for new members shall be by invitation only.


Contributing to communities
User contribution posts in communities shall conform to the post structure required for this type of community. 
Post structures are forced by the community creator at the time of creating the community. Post structures may be changed by the community.


Post interaction
Users shall be able to reply to posts.
Post writer shall be notified about replies to his/her post.

User communication
Users shall be able to message one another by sending direct messages via asynchronous communication means, without the expectation of immediate response. 

Tagging content

Searching content

Basic search
Advanced search
Filtering (see User interface design)


