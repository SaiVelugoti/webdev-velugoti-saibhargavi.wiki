# EveTrack

With a lot of events happening around the world, people often try to find the events of their interest and make it to some of the events. Also, they would like to follow other users and see that events that they are attending.

This project provides an interface where users can register for events, follow other users and check out the events on their profile. 

## Domain objects
- Events
- Comments/Reviews about the event
- Interested Events

## Human users:
- Admin of the system
- Registered users
- Unregistered users

## Using the website
Admin:
- Can create/update/delete users upon request
- Can add an event to the list
- Can view/update/remove any event

Registered Users
- Can check the event details
- Can add an event to wishlist
- Can add/update/delete comments for an event

Unregistered Users
- Can register for the website
- Can search for events
- Can view comments for an event

## Human user relations with other users and domain objects
- Admin: Add the event to the list, Block/Unblock a user, Review and reply to comments of the user
- Registered users: Search for events, Can provide reviews to an event, Add an event to wishlist
- Unregistered users: Search for events, view reviews, can register for the website

## Domain relations with other domain objects
* Event: Each event can belong to different categories (Ex: Music, Tech)
* Event: Can have any number of reviews
* An event can be part of wishlist for many users
* Interested Events(Wishlist) can have any number of events
* Each event can have any number of reviews
* Reviews can be written for the entire website or for a particular event