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

## `Breweries`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`location` | string | not null
`description` | string | not null
`logoUrl` | string | not null


## `Beers`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`brewery_id` | string | not null, foreign key referencing `Breweries`
`beer_type` | string | not null, foreign key referencing `Styles`
`description` | string | not null, unique

## `Styles`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`description` | string | not null



