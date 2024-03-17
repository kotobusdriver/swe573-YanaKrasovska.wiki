# Software Requirements Specification: A Web-Based Community Platform

## Definition of a community within the system-to-be
A community within this system is defined as a user-created, thematic space centered around a specific topic or interest. Communities are structured around posts, comments, and interactions that follow a predefined set of rules and guidelines. 

## Purpose of the Web-Based Community Platform

The system of the web-based community platform shall provide a user with a wide array of pre-defined tools and options for selection to construct a community centered around a user-defined topic.

## Platform Requirement

The system shall be a web-based application, accessible and operable exclusively through standard web browsers without the need for any specialized client-side software installation.

## I. User Interface in the system

1. The system shall present information to users in a feed-like format, enabling dynamic content streaming based on user preferences and interactions. 
1. Feed content will be categorizable and filterable through the use of content tags and page view filters.

## II. Front and Home Page of the system

1. For an unregistered/unlogged user, the front page shall present a selection of posts from the most active communities; this selection may include the most recent posts, most popular posts, and posts from communities geographically close to the location of this unregistered/unlogged user.
1. For registered/logged-in users, the home page shall present the updates (recent activities) from the communities this user is subscribed to, as well as posts of the users he/she follows.
1. The system shall offer personalized content recommendations to users based on their activity history and preferences to enhance user engagement.

## III. Registration in the system

1. For a user to register, the system shall require, as a minimum, an email, a name (or nickname), a password, and a description in the user profile.
1. The system shall implement CAPTCHA verification during registration to prevent automated bot registrations.
1. After the user has registered, the system creates his/her minimal user profile with the information the user provided during the registration.

## IV. Authentication (logging-in) in the system

1. The system shall authenticate users attempting to log in by the email and password they provided during registration.
1. Users shall have the ability to recover their accounts through a secure account recovery process if they forget their login credentials.


## V. Types of Users in the system

1. Immediately upon registering with the system and before joining any community, all users shall be of type "user".
1. Upon joining a community, a user shall be assigned the type "community member" by the system.
1. The system shall assign the role of "community administrator" to the user immediately upon him/her creating a community.
1. The community administrator may assign the role of "community moderator" to at least one community member or himself/herself.

## VI. User Communication in the System

1. Users across the system shall be able to message one another by sending direct messages via asynchronous communication means, without the expectation of immediate response. 
1. A user may follow any other user registered in the system, thus becoming a follower. 
1. Where a user follows other users, the followed users' posts shall be displayed on the follower's home page.
1. Users shall be able to easily report other users' behaviour to the community moderator by sending the community moderator a direct message.


## VII. Community Administration

1. Any community may have up to five community administrators and an unlimited number of community moderators. 
1. The community administrator may leave the community he/she created. Before doing so, he/she shall designate at least one member of the community as a community administrator. 
1. The community administrator shall not have the right to unsubscribe community members.


### VII.A. Creating a Community

1. Any user registered and logged in the system may create an unlimited number of communities.
1. When a user creates a community, the system shall assign the role "community administrator" to that user. 
1. The system shall offer a template community profile to be filled in by the user in order to create a community; this will ensure consistency in appearance and structure across the communities on the platform.
1. When a user is creating a community, the system shall check that the community name is unique. 
1. When a user is creating a community, the minimum information to complete the creation process shall be entering the community name, community description and setting the community visibility in the relevant fields of the community profile.
1. A community shall have two visibility modes: public and private.
1. Having created a community, the community administrator shall be able to create and save a template for all posts in that community.
1.1. The post templates created and saved by the community administrator shall be made available to all members of that community at the time of writing and sending a post in that community.
1.1. The system shall ensure that all user contributions within a community adhere to one of the pre-defined post templates (see above) for that community, to maintain consistency and quality of content across the community.

### VII.B. Editing a Community
1. After a community is created, the community administrator shall be able to edit the text in its profile fields; the community administrator shall not be able to edit the name of the community.

### VII.C. Community visibility

1. When creating a community, the user may make the community either public or private. 
1. A public community shall be open for subscription to all registered and logged system users.
1. All posts in the public community shall be public and visible to all system users irrespective of the registration or logged-in status.
1. If the community is private, only its name and description shall be public and visible to all system users irrespective of registration or login status.
1. In a private community, all user posts shall be private and visible only to the community members.
1. In a private community, all comments and reactions to posts shall also be private and visible only to the community members.


### VII.D. Deleting a Community

1. The system shall not provide any mechanism to delete a community once it is created.

### VII.E. Archiving a Community

1. The system shall provide a process for community administrators to archive the community.
1. This process shall include confirmation steps to prevent accidental archiving.
1. When archived, the community shall become read-only for all users, including community members and administrators. 
1. The system shall ensure that no new posts, comments, or reactions can be added to the archived community
1. Archived public community content shall remain viewable and searchable for the system users.
1. Archived private community content shall remain viewable and searchable for its community members only.

### VII.F. Moderation within Communities

1. Community rules and guidelines shall be prominently displayed for new members upon joining and accessible at all times to all community members.
1. A community administrator may assign the role of community moderator to any community member, as well as to himself/herself. 
1. A community moderator may delete posts and comments that contain offensive content. 
1. Types of offensive content shall be described in the community rules. 
1. A moderator shall be able to suspend community members by temporarily blocking their ability to post new content, react to new content, or reply to new content. 
1. A moderator shall hold an exclusive right to unsubscribe a community member.


## VIII. Communication in Communities

### VIII.A.  Subscribing to Communities

1. A registered and logged-in user of the system may subscribe to and become a member of any number of communities. 
1. A community member may unsubscribe and stop being a member of any and all communities he had been a member of before. 
1. Subscription to private communities for new members shall be by invitation only.
1. A member of a private community shall be able to send an invitation to another user registered in the system to subscribe to that private community.

### VIII.B. Contributing to Communities

1. User contribution posts in communities shall be enforced to conform to the post template(s) for this community set by the community administrator.
1. Before posting a post to a community, the system shall verify that the post has a title, its body meets the minimum required character length, and that the text in the body does not exceed the maximum length.
1. A community member may edit and delete their posts at any time; upon doing so, the system shall tag the post as "edited", or shall replace the post with a "deleted" tag, as appropriate. 

### VIII.C. Interaction within Communities

1. Community members shall be able to leave comments on posts in the communities. 
1. The system shall support multimedia posts, allowing users to include images, videos, and links within their posts.
1. Community members shall be able to leave reactions on posts in the communities.
1. These reactions shall be represented by a predefined set of emoticons, enabling users to convey a range of emotions towards the post. 
1. The post writer shall be notified about comments and reactions to his/her post. 
1. Community members shall be able to flag posts and comments that contain offensive content. 
1. The system shall notify the community moderator(s) about flagged posts and comments by sending them an automated direct message with the following structure: "[Community member username] flagged [link to flagged content]"

## IX. Content Management within Communities

### IX.A.  Tagging Content
1. A user may choose to append a tag to his/her post and shall be free to define a tag.
1. When a user creates a post, the system shall offer him/her a list of tags previously defined by this user, as well as a list of top 10 popular tags within the community.

### IX.B. Searching and Filtering Content

#### Basic Search
1. The system shall allow text search across posts, comments, community, and user profiles in all public communities, including archived ones.
1. Basic Search shall provide an option to include or exclude content from archived communities in the search results.
1. Users shall have the ability to sort search results by relevance, date (newest or oldest first), and popularity (e.g., number of reactions or comments).

#### Advanced Search
1. Sorting as described in Basic Search 2. shall apply to advanced search.
1. The system shall allow users to perform advanced searches using a combination of text, tags, author names, and time frames(e.g., created or updated within a time frame).
1. Advanced Search shall offer filters to limit searches by content type (e.g., posts, comments, user profiles, and community descriptions).
1. The system shall enable users to filter search results by a specific community by typing in the community name in the specially designated field on the advanced search pane.
1. In the Advanced Search interface users shall be able to use search operators (e.g., AND, OR, NOT).

## X. Types of Data in the System

* Textual Content: posts, comments, community descriptions, user profiles, messages, and tags. Text fields have minimum and maximum length requirements to ensure clarity and conciseness.

* Multimedia Content: images, videos, and links within posts, allowing communities to share and discuss visual and multimedia resources effectively.

* User Data: registration information, including email, name or nickname, password, and a brief description in the user's profile. Also includes user types (user, community member, community administrator, community moderator) and their interactions within the system (follows, messages, etc.).

* Community Data: community names, descriptions, visibility settings (public or private), and post templates designed by community administrators to standardize content creation within the community.