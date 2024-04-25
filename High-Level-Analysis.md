Welcome to the INT2-Monday-Spring2024-Team-3 wiki!
## High-Level Context Diagram
![high_level_diagram1](https://github.com/gcivil-nyu-org/INT2-Monday-Spring2024-Team-3/assets/143768899/36d0a24f-33e6-4554-8f2c-a7725e4b6e50)
## Activity Diagram
### Search and Browse Events: User Search
![image](https://github.com/gcivil-nyu-org/INT2-Monday-Spring2024-Team-3/assets/42876369/67660fa3-1a30-4c7e-a7f0-932097588db1)
### Search and Browse Events: Events Search
![image](https://github.com/gcivil-nyu-org/INT2-Monday-Spring2024-Team-3/assets/42876369/7c6f518c-02bb-4491-9c43-b9e9f243e06d)

## User Personas
### Persona 1 Admin
This persona is for platform moderators. They are essentially the super users. In addition to most the epics of user persona, they also have access to the "User Management" and "Moderating Reviews" epics, which allows they to remove unfriendly comments and even suspend an account. Admin DO NOT have access to Account Registration so that not everyone can just gain access to an admin account. Admin accounts should be added manually by code maintainers.  
### Persona 2 User
This persona is our major clients. They are the NYU event explorers who use our websites to find their interests and meet with new people. As such, they have access to the epics including "Recommendation System", "Search and Browse Events", "View, Rate and Review events" and "User Community".

## Epics & User Stories
### User Management - Admin. 
Admin to mange user to check  user action. 
* As a admin, I want to lock the users who break the rule. 
* As a admin, I want to suspend accounts that violate the community regulations. 
* As a admin, I want to remove inappropriate comments in the review section. 
### Account Registration and Management - User
Users can register their account using their email and password to access the website. They can also reset their password in case they forget it.
* As a user, I want to register an account using my NYU email address and a password I provide.  
* As a user, I want to log in to the website using my NYU email and password.  
* As a user, I want to reset my password through email in case I forget it.  
### Homepage and Recommendation - Admin, User
Users can see recommend event in homepage.   
* As a user, I want to see recent available events when I enter the homepage.     
* As a user, I want to have a personalized recommendation system that can feed events based on my preferences and history.  
### Search and Browse Events - Admin, User
Users can find events by using filter, such as keyword cast or other.  
* As a user, I want to be able to search for an event by keyword  
* As a user, I want to be able to search for an event by cast  
* As a user, I want to be able to save my search history so that I can quickly access previously searched items and tailor my browsing experience accordingly during future visits.  
* As a user, I want to be able to clear my search history so that I have more privacy.  
* As a user, I want to be able to browse events by category  
* As a user, I want to be able to see the result in the order of average rating  
* As a user, I want to be able to see the result in the order of price range  
* As a user, I want to be able to see the result in the order of release and ending date (calendar maybe in the future?)  
* As a user, I want to be able to see the result filtered by discount availability  
* As a user, I want to be able to search for other users by their usernames or NYU ID  
### View, Rate and Review an event - Admin, User  
Users can rating or review after the event end.    
* As a user, I want to be able save an event to the “interested in” list as browsing the events  
* As a user, I want to be able to browse all the events I’ve saved in the interest list  
* As a user, I want to be able to remove an event from my interest list  
### User Community - Admin, User
Users can chat or create chat group and talking another another user, admin to check review.  
* As a user, I want to chat with another user.  
* As a user, I want to be able to join a group chat of a show that I am interested in.
* As a admin, i want to delete some user's rude and rancidity review. 

