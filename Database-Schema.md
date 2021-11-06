# Drivr Database Schema
![Drivr Database Schema](https://i.ibb.co/vjBw67N/Drivr-Schema.png)

# `users`
| column name | data type | details |
| -- | -- | -- |
| id | integer | not null, primary key |
| username | string | not null, unique | 
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

# `albums`
| column name | data type | details |
| -- | -- | -- |
| userId | int | not null, foreign key |
| title | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table

# `images`
| column name | data type | details |
| -- | -- | -- |
| userId | integer | not null, foreign key |
| albumId | integer | not null, foreign key |
| imageUrl | string | not null | 
| content | text | not null | 
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table
* `albumId` references `albums` table

# `comments`
| column name | data type | details |
| -- | -- | -- |
| userId | int | not null, foreign key |
| imageId | int | not null, foreign key |
| comment | text | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table
* `imageId` references `images` table
