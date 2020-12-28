Schema for PostgresQL using Sequelize ORM.

## `Users`
| Column Name    | Data Type | Details                        |
|----------------|:---------:|--------------------------------|
| id             | integer   | not null, primary key          |
| firstName      | string    | not null                       |
| lastName       | string    | not null                       |
| lastIp         | string    | not null                       |
| username       | string    | not null, indexed, foreign key |
| email          | string    | not null, indexed, foreign key |
| profilePic     | string    | no constraints                 |
| hashedPassword | string    | not null                       |
| createdAt      | datetime  | not null                       |
| updatedAt      | datetime  | not null                       |

* unique `username`
* unique `email`
* `profilePic` will be URL to picture using [AWS](https://aws.amazon.com/s3/)


## `Blogs`
| Column Name | Data Type | Details                               |
|-------------|:---------:|---------------------------------------|
| id          |  integer  | not null, primary key                 |
| ownerId     |  integer  | not null, foreign key                 |
| title       |   string  | not null                              |
| handle      |   string  | not null, indexed, unique             |
| isPrivate   |    enum   | not null, values: 'public', 'private' |
| password    |   string  | no constraints                        |
| createdAt   |  datetime | not null                              |
| updatedAt   |  datetime | not null                              |

* `ownerId` references `Users` table and is the owner of the blog
* `handle` will be a unique indexed key that is a URL handle identifier
* `isPrivate` default value is `public`; if private, the blog is password protected


## `User Blogs`
| Column Name           | Data Type | Details                       |
|-----------------------|:---------:|-------------------------------|
| id                    |  integer  | not null, primary key         |
| userId                |  integer  | not null, foreign key         |
| fullPrivileges        |    enum   | not null, values: 'yes', 'no' |
| contributorPrivileges |    enum   | not null, values: 'yes', 'no' |
| moderationPrivileges  |    enum   | not null, values: 'yes', 'no' |

* `userId` references `Users` table
* `fullPrivileges` default value is `no`
* `contributorPrivileges` default value is `yes` (Contributors can write posts, but can't publish them)


## `Posts`
| Column Name       | Data Type | Details                                                                      |
|-------------------|:---------:|------------------------------------------------------------------------------|
| id                |  integer  | not null, primary key                                                        |
| userId            |  integer  | not null, foreign key                                                        |
| blogId            |  integer  | not null, foreign key                                                        |
| title             |   string  | no constraints                                                               |
| body              |    text   | no constraints                                                               |
| quote             |    text   | no constraints                                                               |
| quoteSource       |    text   | no constraints                                                               |
| linkUrl           |   string  | no constraints                                                               |
| linkTitle         |    text   | no constraints                                                               |
| linkCaption       |    text   | no constraints                                                               |
| chatTitle         |    text   | no constraints                                                               |
| chatBody          |    text   | no constraints                                                               |
| audioExternalLink |   string  | no constraints                                                               |
| audioFile         |   string  | no constraints                                                               |
| videoEmbedCode    |    text   | no constraints                                                               |
| postStatus        |    enum   | not null, values: 'draft', 'published', 'scheduled', 'preview'               |
| postType          |    enum   | not null, values: 'text', 'photo', 'quote', 'link', 'chat', 'audio', 'video' |
| publishDate       |  datetime | not null                                                                     |
| createdAt         |  datetime | not null                                                                     |
| updatedAt         |  datetime | not null                                                                     |

* `userId` references `Users` table
* `blogId` references `Blogs` table
* `audioFile` will be URL to file using [AWS](https://aws.amazon.com/s3/)
* `publishDate` will be a date for when a post is to be published; default value is NOW


## `Images`
| Column Name | Data Type | Details               |
|-------------|:---------:|-----------------------|
| id          |  integer  | not null, primary key |
| userId      |  integer  | not null, foreign key |
| url         |   string  | not null              |
| smallSize   |   string  | no constraints        |
| mediumSize  |   string  | no constraints        |
| caption     |   string  | no constraints        |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `userId` references `Users` table
* Uploaded `url` will be the full size of image
* `smallSize` will be a path to small size of uploaded image
* `mediumSize` will be a path to medium size of uploaded image


## `Posts Images`
| Column Name | Data Type | Details               |
|-------------|:---------:|-----------------------|
| postId      |  integer  | not null, foreign key |
| imageId     |  integer  | not null, foreign key |

* `postId` references `Posts` table
* `imageId` references `Images` table


## `Tags`
| Column Name | Data Type | Details                  |
|-------------|:---------:|--------------------------|
| id          |  integer  | not null, primary key    |
| name        |   string  | not null                 |
| slug        |   string  | not null, indexed, unique|

* `slug` will be unique value of tag name (i.e. name value: Stumblr Blog, slug value: stumblr-blog)


## `PostsTags`
| Column Name | Data Type | Details               |
|-------------|:---------:|-----------------------|
| postId      |  integer  | not null, foreign key |
| tagId       |  integer  | not null, foreign key |

* `postId` references `Posts` table
* `tagId` references `Tags` table


## `Likes`
| Column Name | Data Type | Details                                 |
|-------------|:---------:|-----------------------------------------|
| id          |  integer  | not null, primary key                   |
| userId      |  integer  | not null, indexed, foreign key          |
| postId      |  integer  | not null, indexed, foreign key          |
| createdAt   | datetime  | not null                                |
| updatedAt   | datetime  | not null                                |

* `userId` references `Users` table
* `postId` references `Posts` table
* Unique index on `userId` and `postId` to only allow a post to be liked by a user once