<a href="https://ibb.co/XDXtWxn"><img src="https://i.ibb.co/zFsZmV3/Journey.png" alt="Journey" border="0"></a>

## `Users`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| email           | String     | Not Null              |
| user_name       | String(15) | Not Null              |
| hashed_password | String(15) | Not Null, Unique      |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |

## `Journals`

| column name | data type | details          |
|-------------|-----------|------------------|
| id          | integer   | not null         |
| user_id     | integer   | not null, unique |
| title       | string    | not null         |
| created_at  | timestamp | not null         |
| updated_at  | timestamp | not null         |

## `Entries`

| column name | data type | details          |
|-------------|-----------|------------------|
| id          | integer   | not null         |
| journal_id  | integer   | not null, unique |
| title       | string    | not null         |
| description | string    | not null         |
| created_at  | timestamp | not null         |
| updated_at  | timestamp | not null         |