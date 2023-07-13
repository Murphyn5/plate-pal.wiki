```js
store = {
  session: {
    user: {
      userData,
    }
  },
  activity: {
    activity: {
      activityData,
    }
  },
  businesses: {
    businesses: {
      [businessId]: {
        businessData,
      },
    },
    singleBusiness: {
      businessData,
      BusinessOwner: {
        ownerData,
      },
      BusinessImages: 
        [imageId]: {
          imageData,
         },
      BusinessReviews: {
        [reviewId]: {
          reviewData,
          Reviewer: {
            userData,
          },
          ReviewImages: [imagesData],
        },
      },
    },
  },
  reviews: {
    userReviews: {
      [reviewId]: {
        reviewData,
        ReviewImages: 
          [imageId]: {
            imageData,
           },
      },
    },
    businessReviews: {
      [reviewId]: {
        reviewData,
        Reviewer: {
          userData,
        },
        ReviewImages: 
          [imageId]: {
            imageData,
           },
      },
    },
  },
  images: {
    userImages: {
      [imageId]: {
        imageData,
      },
    },
    singleImage: {
      imageData,
      Owner: {
        ownerData,
      },
      Business: {
        businessData,
      },
      Review: {
        reviewData,
      }
    }
  },
};
```