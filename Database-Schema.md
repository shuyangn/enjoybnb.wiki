## **`users`**

|  **column name**  | **data type** |        **details**        |
|:-----------------:|:-------------:|:-------------------------:|
|        `id`       |    integer    |   not null, primary key   |
|     `username`    |     string    | not null, indexed, unique |
|    `first_name`   |     string    |          not null         |
|    `last_name`    |     string    |          not null         |
|      `email`      |     string    | not null, indexed, unique |
| `password_digest` |     string    |          not null         |
|  `session_token`  |     string    | not null, indexed, unique |
|    `created_at`   |    datetime   |          not null         |
|    `updated_at`   |    datetime   |          not null         |

* index on ``username``, ``email``, ``session_token``, unique: true

## **`reservations`**
| **column name** | **data type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|    `check_in`   |      date     |            not null            |
|   `check_out`   |      date     |            not null            |
|   `num_guests`  |    integer    |            not null            |
|    `user_id`    |    integer    | not null, indexed, foreign key |
|    `room_id`    |    integer    | not null, indexed, foreign key |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |

* index on ``user_id``, ``room_id``, foreign key
* ``user_id`` references ``users`` table
* ``room_id`` references ``rooms`` table

## **`rooms`**
| **column name** | **data type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|      `lat`      |    decimal    |            not null            |
|      `long`     |    decimal    |            not null            |
|  `description`  |      text     |            not null            |
|   `max_guests`  |    integer    |            not null            |
|  `num_bedrooms` |    integer    |            not null            |
| `num_bathrooms` |    integer    |            not null            |
|     `price`     |    integer    |            not null            |
|      `city`     |     string    |            not null            |
|    `owner_id`   |    integer    | not null, indexed, foreign_key |
|   `image_urls`  |     array     |            not null            |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |

* index on ``owner_id``, foreign key
* ``owner_id`` references ``users`` table

## **`reviews`**
| **column name** | **data type** |           **details**          |
|:---------------:|:-------------:|:------------------------------:|
|       `id`      |    integer    |      not null, primary key     |
|      `body`     |      text     |            not null            |
|   `author_id`   |    integer    | not null, indexed, foreign_key |
|    `room_id`    |    integer    | not null, indexed, foreign_key |
|     `rating`    |    integer    |            not_null            |
|   `created_at`  |    datetime   |            not null            |
|   `updated_at`  |    datetime   |            not null            |

* index on ``author_id``, ``room_id``, foreign key
* ``author_id`` references ``users`` table
* ``room_id`` references ``rooms`` table
