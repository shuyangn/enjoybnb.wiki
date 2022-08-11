## HTML
* ``GET StaticPagesController#root``

## API Endpoints

### ``users``
* ``GET api/users/:id`` - get user profiles
* ``POST api/users`` - sign up

### ``sessions``
* ``GET api/session`` - log in
* ``DELETE api/session`` - log out

### ``rooms``
* ``GET api/rooms`` - all rooms index
* ``GET api/rooms/:id`` - one room details
* ``POST api/rooms`` - create a new room
* ``PATCH api/rooms/:id`` - edit a room
* ``DELETE api/room/:id`` - delete a room

### ``reservations``
* ``GET api/users/:id/reservations`` - show a user's reservations
* ``POST api/reservations`` - make a reservation
* ``PATCH api/reservations/:id`` - edit a reservation
* ``DELETE api/reservations/:id`` - delete a reservation

### ``reviews``
* ``GET api/rooms/:id/reviews`` - get a room's reviews
* ``POST api/reviews`` - create a review
* ``DELETE api/reviews/:id`` - delete a review