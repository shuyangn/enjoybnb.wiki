```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Sean',
                firstName: 'Sean',
                lastNname: 'Xiao',
                email: 'hello@gmail.com'
            },
            2: {
                id: 2,
                username: 'Tracer',
                firstName: 'Yibo',
                lastName: 'Wang',
                email: 'world@gmail.com'
            }
        },
        rooms: {
            1: {
                id: 1,
                long: 121.469170,
                lat: 31.224361,
                description: '2b1b, near river',
                maxGuests: 4,
                numBedrooms: 2,
                numBathrooms: 2,
                price: 300,
                city: 'Beijing',
                ownerId: 1
            },
            2: {
                id: 2,
                long: 116.983330,
                lat: 36.666668,
                description: 'comfortable as home',
                maxGuests: 4,
                numBedrooms: 2,
                numBathrooms: 2,
                price: 250,
                city: 'New York',
                ownerId: 2
            }
        },
        reservitions: {
            1: {
                id: 1,
                checkIn: 8/5/2022,
                checkOut: 9/5/2022,
                numGuests: 2,
                userId: 2,
                roomId: 1
            },
            2: {
                id: 2,
                checkIn: 9/5/2022,
                checkOut: 10/5/2022,
                numGuests: 2,
                userId: 1,
                roomId: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                body: 'Nice',
                authorId: 2,
                roomId: 1,
                rating: 5
            },
            2: {
                id: 2,
                body: 'Good',
                authorId: 1,
                roomId: 2,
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