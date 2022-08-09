```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Sean',
                first_name: 'Sean',
                last_name: 'Xiao',
                email: 'hello@gmail.com'
            },
            2: {
                id: 2,
                username: 'Tracer',
                first_name: 'Yibo',
                last_name: 'Wang',
                email: 'world@gmail.com'
            }
        },
        rooms: {
            1: {
                id: 1,
                long: 121.469170,
                lat: 31.224361,
                description: '2b1b, near river',
                max_guests: 4,
                num_bedrooms: 2,
                num_bathrooms: 2,
                price: 300,
                city: 'Beijing',
                owner_id: 1
            },
            2: {
                id: 2,
                long: 116.983330,
                lat: 36.666668,
                description: 'comfortable as home'
                max_guests: 4,
                num_bedrooms: 2,
                num_bathrooms: 2,
                price: 250,
                city: 'New York',
                owner_id: 2
            }
        },
        reservitions: {
            1: {
                id: 1,
                check_in: 8/5/2022,
                check_out: 9/5/2022,
                num_guests: 2,
                user_id: 2,
                room_id: 1
            },
            2: {
                id: 2,
                check_in: 9/5/2022,
                check_out: 10/5/2022,
                num_guests: 2,
                user_id: 1,
                room_id: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                body: 'Nice',
                author_id: 2,
                room_id: 1,
                rating: 5
            },
            2: {
                id: 2,
                body: 'Good',
                author_id: 1,
                room_id: 2,
                rating: 3
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ['Incorrect username/password combination'],
        reservationForm: ['Selected dates are not available for this spot']
    },
    session: { currentUserId: 1 }
}