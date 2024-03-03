# Software Requirements Specification: A Web-Based Community Platform

## Purpose of the Web-Based Community Platform

The system of the web-based community platform shall provide a user with a wide array of pre-defined tools and options for selection to construct a community centered around a user-defined topic.

## Platform Requirement

The system shall be a web-based application, accessible and operable exclusively through standard web browsers without the need for any specialized client-side software installation.

## User Interface Design

The system shall present information to users in a feed-like format, enabling dynamic content streaming based on user preferences and interactions. Feed content will be categorizable and filterable through the use of content tags and page view filters.

## Front/Home Page of the System

- For an unregistered/unlogged user, the front page shall present a selection of posts from the most active communities; this selection may include the most recent posts, most popular posts, and posts from communities geographically close to the location of this unregistered/unlogged user.
- For registered/logged-in users, the front page shall present the updates (recent activities) from the communities this user is subscribed to, as well as posts of the users he/she follows.

## Registration

For a user to register, the system shall require an email, a name (or nickname), and a password.

## Authentication

After registration, the system shall authenticate users by the email and password they provided during registration.

## Types of Users

1. Immediately upon registering with the system and before joining any community, all users shall be of type "user".
1. Upon joining a community, a user shall be assigned the type "community member" by the system.
1. The system shall assign the role of "community administrator" to the user immediately upon him/her creating a community.
1. The community administrator may assign the role of "community moderator" to at least one community member or himself/herself.

## User Communication in the System

Users across the system shall be able to message one another by sending direct messages via asynchronous communication means, without the expectation of immediate response. Users may choose to "follow" other users thus becoming followers. A user may follow any other user registered in the system. Where a user follows other users, the followed users' posts shall be displayed on the follower's

## Community Administration

Any community may have up to five community administrators and an unlimited number of community moderators. The community administrator may leave the community he/she created. Before doing so, he/she shall designate at least one member of the community as a community administrator. The community administrator shall not have the right to unsubscribe community members.

## Creating a Community

Any user registered and logged in the system may create a community. When a user creates a community, the system shall assign the role "community administrator" to that user. When a user is creating a community, the system shall check that the community name is unique. When a user is creating a community, the minimum information to finalize the creation process shall be community name and community description.

## Visibility

When creating a community, the creator may make the community either public or private. If the community is private, all user posts shall be private. If the community is public, a subscribed user who starts a post shall be able to select post visibility either as public or private. All comments and reactions to a post whose visibility mode is private shall also be private.

## Deleting a Community

No one shall be able to delete a community. Only the community creator shall be able to archive a community.

## Archiving a Community

Archiving the community means... The community administrator shall be able to archive a community.

## Moderation within Communities

A community administrator may assign the role of community moderator to any community member, as well as to himself/herself. A community moderator may delete posts and comments that contain offensive content. Types of offensive content shall be described in the community rules. A moderator shall be able to suspend community members by temporarily blocking their ability to post new content, react to new content, or reply to new content. A moderator shall hold an exclusive right to unsubscribe a community member.

## Communication in Communities

### Subscribing to Communities

A registered and logged-in user of the system may subscribe to and become a member of any number of communities. A community member may unsubscribe from any and all communities. Subscription to private communities for new members shall be by invitation only.

## Contributing to Communities

User contribution posts in communities shall be enforced to conform to the post structure for this community. Post structures are enforced by the community creator at the time of creating the community. A community member may edit and delete their posts at any time; upon doing so, the system shall tag the post as "edited", or shall replace the post with a "deleted" tag, as appropriate. Post structures may be changed by the community creator.

## Interaction within Communities

Community members shall be able to leave comments on posts in the communities. Community members shall be able to leave reactions on posts in the communities. These reactions shall be represented by a predefined set of emoticons, enabling users to convey a range of emotions towards the post. The post writer shall be notified about comments and reactions to his/her post. Community members shall be able to flag posts and comments that contain offensive content. The system shall notify the community moderator(s) about flagged posts and comments by sending them an automated direct message with the following structure: "[Community member username] flagged [link to flagged content]"

## Content Management within Communities

### Tagging Content

### Searching Content

#### Basic Search

#### Advanced Search

#### Filtering (see User Interface Design)

