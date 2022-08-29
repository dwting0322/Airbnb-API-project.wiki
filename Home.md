My Project: WonderlandBnB 

Clone: AirBnB 

Features: Spots Full CRUD, Reviews

Scorecard: https://docs.google.com/spreadsheets/d/1PK5xCZTq7UD0w1m3HQNa9I8ar8yrRoJSnor7i2t2Jx0/edit#gid=1712141062

Github: https://github.com/dwting0322/Airbnb-API-project

DB Schema: https://github.com/dwting0322/Airbnb-API-project/wiki/Database-Schema

Live Site: https://wonderlandbnb-api-project.herokuapp.com/


Welcome to the WonderlandBnB wiki!

WonderlandBnB is web application inspired by Airbnb that it provides an online marketplace for lodging, primarily homestay for vacation rentals and tourism activities. [Click here to view WonderlandBnB live site.](https://wonderlandbnb-api-project.herokuapp.com/)

**Backend API Readme:**

[Project Backend API Document](https://github.com/dwting0322/Airbnb-API-project/blob/main/backend/README.md)

**Database Schema:**

[Database Schema Image with Relationship](https://user-images.githubusercontent.com/101853690/181859998-cf447ce9-f4fc-427e-8608-a8c9e0d1e0fd.png)

**Pseudocode of your Redux State Shape:**

<!-- store = {
    session: {},
    spots: {
        ...normalizedData, optionalOrderedList: []
        },
    reviewsForOneSpot: {
        ...normalizedData, optionalOrderedList: []
        },
    bookings: {
        ...normalizedData, optionalOrderedList: []
        },
    images: {
        ...normalizedData, optionalOrderedList: []
        }
} -->
```js
store = {
    session: {},
    spots: {
       spotId: {
           id,
           ownerId,
           address,
           city,
           lat,
           lng,
           name,
           description,
           price,
           previewImage,
        }
    },
    Reviews: {
        Id: {
            id,
            userId,
            spotId,
            review,
            stars
        }
    }
}
```
**This Project is built with**

* JavaScript
* PostgreSQL
* Sequelize
* Express
* React
* Redux

**Features List:**
[CRUD List](https://github.com/dwting0322/Airbnb-API-project/wiki/Features-List)

### Feature Directions:
Home Page Demo User You will be able to test the feature without signing up by click on the "Demo User" button.

**Log in page**
![image](https://user-images.githubusercontent.com/101853690/187106795-fff2be67-170f-4cf5-a1e0-e491c5002b85.png)


**Sign up page:**

![image](https://user-images.githubusercontent.com/101853690/187105990-c762a3e6-e9f9-41ff-a184-5271466ab51c.png)


**Home page:**
![image](https://user-images.githubusercontent.com/101853690/187106417-ec37c8e8-f939-47ae-b93b-1985ed45c670.png)


**Spot Detail page:**
![image](https://user-images.githubusercontent.com/101853690/187106162-3b7b5edf-9f18-46de-bea1-c0bacbd6759e.png)
![image](https://user-images.githubusercontent.com/101853690/187106297-48dfa5a4-433c-471d-bee5-2af8595c2941.png)


**Create Spot page:**
![image](https://user-images.githubusercontent.com/101853690/187106713-d9d822d2-d664-4a6b-8f30-4b260c38d416.png)


**Managing Spots page:**
![image](https://user-images.githubusercontent.com/101853690/187106488-1e233b3d-10ac-4a10-a5b0-fede451ea5c7.png)


**Managing Reviews page:**
![image](https://user-images.githubusercontent.com/101853690/187106601-42d0c9ce-a1e6-4d54-bd16-c6d295893200.png)

