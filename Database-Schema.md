<a href="https://dbdiagram.io/d/621e5d2954f9ad109a3e6fd4"><strong>Database Schema »</strong></a>
<br />

<img src="https://capstone-slack-clone.s3.amazonaws.com/schema.png" width="600" height="550">
<br />

# User
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | not null, pk     |
| email          | string(255)   | not null, unique |
| username       | string(50)    | not null, unique |
| display_name   | string(100)   | not null         |
| image_url      | string(255)   | not null         |
| hashedPassword | binary string | not null         |
| createdAt      | datetime      | not null         |
| updatedAt      | datetime      | not null         |

<br />

# Channel
| column name  | data type   | details            |
|--------------|-------------|--------------------|
| id           | integer     | not null, pk       |
| host_id      | integer     | not null, fk(User) |
| title        | string(100) | not null           |
| topic        | string(255) | not null           |
| createdAt    | datetime    | not null           |
| updatedAt    | datetime    | not null           |

<br />

# Message
| column name | data type   | details                |
|-------------|-------------|------------------------|
| id          | integer     | not null, pk           |
| author_id   | integer     | not null, fk(User)     |
| content     | text        | not null               |
| channel_id  | integer     | not null, fk(Channel)  |
| createdAt   | datetime    | not null               |
| updatedAt   | datetime    | not null               |
