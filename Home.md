Welcome to the Airbnb-API-project wiki!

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
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
}
```
**Features List:**
[CRUD List](https://github.com/jakeye25/aa-AirBnB-backend-project/wiki/Features-List)
