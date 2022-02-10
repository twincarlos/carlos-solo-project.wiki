## `Users`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |      not null, PK   |
|          email          |      varchar(50)     |   not null, unique  |
|        firstName        |      varchar(50)     |       not null      |
|         lastName        |      varchar(50)     |       not null      |
|      hashedPassword     |      varchar(50)     |       not null      |
|          isHost         |        boolean       |       not null      |
|          image          |        varchar       |       not null      |

## `Spots`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |      not null, PK   |
|           name          |      varchar(50)     |   not null, unique  |
|         userId          |       integer        |       not null      |
|         address         |      varchar(50)     |   not null, unique  |
|           city          |      varchar(50)     |       not null      |
|          state          |      varchar(50)     |       not null      |
|          country        |      varchar(50)     |       not null      |
|         lattitude       |        decimal       |       not null      |
|         longitude       |        decimal       |       not null      |
|          price          |        decimal       |       not null      |
|        numOfGuests      |        integer       |       not null      |
|          rating         |        decimal       |       not null      |

## `Bookings`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |     not null, PK    |
|         spotId          |       integer        |       not null      |
|         userId          |       integer        |       not null      |
|         checkIn         |    datetime-local    |       not null      |
|         checkOut        |    datetime-local    |       not null      |
|          status         |        varchar       |       not null      |

## `Reviews`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         spotId          |        integer       |       not null      |
|         userId          |        integer       |       not null      |
|         review          |        varchar       |       not null      |
|         rating          |        integer       |       --------      |

## `Wishlists`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         userId          |        integer       |       not null      |
|          name           |      varchar(50)     |   not null, unique  |

## `Wishlist_Details`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|       wishlistId        |        integer       |       not null      |
|         spotId          |        integer       |       not null      |

## `Images`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |        integer       |     not null, PK    |
|         spotId          |        integer       |       not null      |
|           url           |        varchar       |       not null      |