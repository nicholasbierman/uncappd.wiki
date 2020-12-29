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

* `Users` hasMany `Checkins` association

## `Breweries`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`location` | string | not null
`description` | string | not null
`logo_url` | string | not null
`createdAt` | datetime | not null

* `Breweries` hasMany `Beers` association
* `Breweries` belongsTo `Checkins` association

## `Checkins`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key referencing `id` column on `Users` table
`beer_id` | integer | not null, foreign key referencing `id` column on `Beers` table
`review` | string | not null
`photo_url` | string | not null
`rating` | numeric(3, 2) | not null
`serving_style` | string | not null
`purchased_location` | string | not null | foreign key referencing `name` column on `Breweries` table


## `Beers`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`abv` | numeric(3, 2) | not null
`ibu` | integer | not null
`brewery_id` | string | not null, foreign key referencing `Breweries`
`beer_type` | string | not null, foreign key referencing `name` column on `Beer Types` table
`beer_description` | string | not null, unique
`createdAt` | datetime | not null

* `Beers` hasOne `Beer_Types` association
* `Beers` belongsTo `Checkin` association

## `Beer_Types`
Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`beer_type_description` | string | not null



