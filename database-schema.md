<a href="https://dbdiagram.io/d/621d63db54f9ad109a35f71a"><strong>Database Schema »</strong></a>
<br />

<img src="https://raw.githubusercontent.com/wiki/mdepree5/cheatsheets/images/cheatsheets-db.png" width="600" height="550">
<br />

# Users
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | not null, pk     |
| username       | string(50)    | not null, unique |
| email          | string(255)   | not null, unique |
| hashedPassword | binary string | not null         |
| createdAt      | datetime      | not null         |
| updatedAt      | datetime      | not null         |

<br />

# Comments
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, pk           |
| writerId    | integer   | not null, fk(User)     |
| projectId   | integer   | not null, fk(Projects) |
| content     | text      | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

<br />

# Steps
| column name | data type   | details                |
|-------------|-------------|------------------------|
| id          | integer     | not null, pk           |
| projectId   | integer     | not null, fk(Projects) |
| content     | text        | not null               |
| mediaURL    | string(255) | not null               |
| createdAt   | datetime    | not null               |
| updatedAt   | datetime    | not null               |

<br />

# Projects
| column name  | data type   | details            |
|--------------|-------------|--------------------|
| id           | integer     | not null, pk       |
| userId       | integer     | not null, fk(User) |
| title        | string(100) | not null           |
| description  | string(255) | not null           |
| dependencies | text        | not null           |
| mediaURL     | string(255) |                    |
| createdAt    | datetime    | not null           |
| updatedAt    | datetime    | not null           |

