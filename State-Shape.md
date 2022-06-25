```js
store = {
    session: {},
    bees: {
        beeId: {
            beeData,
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
            bee: {beeData for the booking}
        },
        optionalOrderedList: []
    }
}
```