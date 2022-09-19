```
store = {
	session: {
	         [user]: {
		       id,
		       firstName,
		       lastName,
		       email,
		       username
                 },
        },
	spots:  {
		getAllSpots: {
			[spotId]: {
				id,
                                ownerId,
                                address,
                                city,
                                state,
                                country,
                                latitue,
                                longitude,
                                price,
                                description,
                                name,
                                createdAt,
                                updatedAt,
                                avgRating,
                                previewImage
                        },
               },
               getASpot: {
			[spotId]: {
				id,
                                ownerId,
                                address,
                                city,
                                state,
                                country,
                                latitude,
                                longitude,
                                price,
                                description,
                                name,
                                createdAt,
                                updatedAt,
                                avgRating,
                                previewImage,
                                [Images]: {
	                                id,
                                        imageableId,
                                        url
                                },
                                [Owner]: {
				       id,
                                       firstName,
                                       lastName
			        },
                         },
                 getAUsersSpot: {
			      [spotId]: {
				      id,
                                      ownerId,
                                      address,
                                      city,
                                      state,
                                      country,
                                      latitude,
                                      longitude,
                                      price,
                                      description,
                                      name,
                                      createdAt,
                                      updatedAt,
                                      avgRating,
                                      previewImage
                              },
                },
    },
    reviews: {
	    getSpotsReviews: {
		    [review.id]: {
			    id,
                            userId,
                            spotId,
                            review,
                            stars,
                            createdAt,
                            updatedAt,
			    [Images]: {
				    id,
                                    imageableId,
                                    url
                            },
                    },
            },
            getUserReviews: {
	            [review.id]: {
		            id,
                            userId,
                            spotId,
                            review,
                            stars,
                            createdAt,
                            updatedAt,
		            [Spot]: {
			          id,
                                  ownerId,
                                  address,
                                  city,
                                  state,
                                  country,
                                  description,
                                  price,
                                  name
		            },
		            [Images]: {
			          id,
                                  imageableId,
                                  url
		            },
                    },
           },
    },
};
