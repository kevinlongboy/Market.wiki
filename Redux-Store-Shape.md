_Pseudo code for the Redux store state._

```js
const store = {


    // SLICE 1
    session: {

        // Branch A
        user: {
            id: Number,
            firstName: String,
            lastName: String,
            email: String,
            username: String,
            url: String,
            token: String,
        }
    },


    // SLICE 2
    departments: {

        // Branch A
        allDepartments: [
            {
                id: Number,
                name: String,
                url: String,
            },
        ],

        // Branch B
        singleDepartmentDetails: {
            id: Number,
            name: String,
            url: String,
            // normalized object
            Products: [
                {
                    id: Number,
                    name: String,
                    brand: String,
                    price: Number,
                    description: String,
                    numReviews: Number,
                    avgRating: Number,
                    previewImage: String,
                },
            ],
        },
    },


    // SLICE 3
    products: {

        // Branch A
        singleProductDetails: {
            id: Number,
            name: String,
            brand: String,
            price: Number,
            description: String,
            numReviews: Number,
            avgRating: Number,
            Department: {
                id: Number,
                name: String,
            },
            // normalized object
            ProductImages: [
                {
                    id: Number,
                    productId: Number,
                    url: String,
                },
            ]
        }
    },


    // SLICE 4
    cart: {

        // Branch A
        allProductsByUser: {
            userId: Number,
            subtotal: Number,
            Products: [
                {
                    cartId: Number,
                    departmentId: Number,
                    productId: Number,
                    name: String,
                    brand: String,
                    price: Number,
                    description: String,
                    previewImage: String,
                },
            ]
        }
    },


    // SLICE 5
    orders: {

        // Branch A
        // normalized object
        allOrdersByUser: {
            [orderId]: {
                id: Number,
                userId: Number,
                status: String,
                total: Number,
                createdAt: String,
                Products: [
                    {
                        id: Number,
                        departmentId: Number,
                        name: String,
                        brand: String,
                        price: Number,
                        description: String,
                        previewImage: String,
                    },
                ]
            }
        },
    },


    // SLICE 6
    reviews: {

        // Branch A
        // normalized object
        singleProductReviews: {
            [reviewId]: {
                id: Number,
                productId: Number,
                userId: Number,
                rating: Number,
                title: String,
                description: String,
                createdAt: String,
                updatedAt: String,
                User: {
                    id: Number,
                    firstName: String,
                    lastName: String,
                    username: String,
                },
            }
        },

        // Branch B
        // normalized object
        allReviewsByUser: {
            [reviewId]: {
                id: Number,
                productId: Number,
                userId: Number,
                rating: Number,
                title: String,
                description: String,
                createdAt: String,
                updatedAt: String,
                Product: {
                    id: Number,
                    departmentId: Number,
                    name: String,
                    price: Number,
                    description: String,
                    previewImage: String,
                }
            }
        }
    },


    // SLICE 7
    favorites: {

        // Branch A
        allProductsByUser: {
            userId: Number,
            Products: [
                {
                    favoriteId: Number,
                    departmentId: Number,
                    productId: Number,
                    name: String,
                    brand: String,
                    price: Number,
                    description: String,
                    previewImage: String,
                },
            ]
        }
    },
}
```