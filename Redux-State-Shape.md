## Redux State Shape

```store = {
    session: {
        id,
        firstName,
        lastName,
        email,
        token,
    },
    spots: {
        spotId: {
            id,
            address,
            city,
            country,
            createdAt,
            description,
            lat,
            lng,
            name,
            ownerId,
            previewImage,
            price,
            state,
            updatedAt,   
           },
         
     }
    reviews: {
        reviewId: {
            id,
            Images: [],
            User: {userData of user that booked}.
            createdAt,
            review,
            star,
            userId,
            updatedAt,
        },
       
    }
}
```