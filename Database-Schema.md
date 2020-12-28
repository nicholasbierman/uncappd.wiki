# Schema for PostgreSQL using Sequelize ORM

## `Users`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashedPassword` | string | not null
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

