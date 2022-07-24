# Pairbnb-project

## Database Schema Design

![airbnb-backend-project (3)](https://user-images.githubusercontent.com/103155560/177633980-0604949e-57b1-4a37-a8fd-5d96e84cef15.png)

## Pseudocode the Redux State Shape

```store = {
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
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```

## Feature List
* Get all Reviews of the Current User
* Get all Reviews by a Spot's id
* Create a Review for a Spot based on the Spot's id
* Edit a Review
* Delete a Review
* Get all of the Current User's Bookings
* Get all Bookings for a Spot based on the Spot's id
* Create a Booking from a Spot based on the Spot's id
* Delete a Booking


