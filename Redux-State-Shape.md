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