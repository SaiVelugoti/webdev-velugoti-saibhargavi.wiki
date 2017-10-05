# GYMStats

With the growing attention towards health, people are more interested in hitting the gym regularly. However, everyone is completely occupied throughout the day. Given this situation, it kills time if the gym is too busy and people have to wait for long hours to get access to the facilities. 

This can be avoided to a great extent if users are provided with the statistics about how busy the gym is at a given time, based on previous data. The website would allow users to search for the gyms at any location, check out the hours when the gym would be free and can register for a spot if the gym provides reservation facility.

## Domain objects
- Gym: Has an admin, registered users, and equipment
- Type of equipment: Each gym divides its equipment into different categories
- Reviews: About the gym facilities or any other related info

## Human users:
- Admin of the gym
- Registered users of the gym
- Unregistered users

## Using the website
Admin:
- Can add a gym to the list
- Monitor(add or delete) the gym equipment from the list
- Update gym timings in case of any change

Registered Users
- Check the timings and crowd of the gym
- Register a slot if the gym permits
- Comment on the gym facilities

Unregistered Users
- Can register for the website
- Check the timings and crowd of the gym
- Check comments posted by registered users

## Human user relations with other users and domain objects
- Admin of the gym: Add the gym to the list, Maintain the list of equipment, Block/Unblock a user, Review and reply to comments of the user
- Registered users of the gym: Use gym equipment, Can provide ratings to a gym and write reviews, Book a slot to use the equipment
- Unregistered users: View the list of gyms, view reviews, register for the gym

## Domain relations with other domain objects
* Gym: Each gym can have any number of categories of equipment
* Gym: Can have any number of reviews
* Type of equipment: A specific type may or may not be available at a gym
* Type of equipment: Ratings can be specific to equipment
* Reviews: Each gym can have any number of reviews
* Reviews: Reviews can be written for the entire facility or a particular equipment