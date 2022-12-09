# Redux Store Shape

There are 3 slices of state that are stored in redux.

* Session
* Spots
* Reviews

The session slice of state stores information regarding the current user for authentication purposes.

The spots slice of state stores the currently loaded spots.

The reviews slice of state stores the currently loaded reviews.

## AirBnb Store Shape:

```js
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
};
```