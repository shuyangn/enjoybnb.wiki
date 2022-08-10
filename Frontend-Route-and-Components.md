The following routes, defined in ``App``, will render components between ``NavBar`` and ``Footer``.

* ``/``
  * ``Root``
* ``/login``
  * ``SessionForm``
* ``/signup``
  * ``SessionForm``
* ``/rooms``
  * ``RoomIndex``
    * ``RoomIndexItem``
* ``/users/:userId``
  * ``ProfileComponent``
    * ``PastReservationIndex``
* ``/reservations/new``
  * ``ReservationForm``
* ``/reservations/:reservationId``
  * ``ReservationComponent``
* ``/reservations/:reservationId/edit``
  * ``ReservationForm``
* ``/search``
  * ``SearchMain``
    * ``SearchRooms``
      * ``SearchRoomsItem``
    * ``Map``
