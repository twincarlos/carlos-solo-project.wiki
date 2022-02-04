## `Users`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |      not null, PK   |
|          email          |      varchar(50)     |   not null, unique  |
|        firstName        |      varchar(50)     |       not null      |
|         lastName        |      varchar(50)     |       not null      |
|      hashedPassword     |      varchar(50)     |       not null      |
|          isHost         |        boolean       |       not null      |

## `Spots`
|       column name       |       datatype       |       details       |
|       -----------       |       --------       |       -------       |
|           id            |       integer        |      not null, PK   |
|           name          |      varchar(50)     |   not null, unique  |
|         userId          |       integer        |       not null      |
|        address        |      varchar(50)     |       not null      |
|         city        |      varchar(50)     |       not null      |
|      state     |      varchar(50)     |       not null      |
|          country         |        boolean       |       not null      |
|          country         |        boolean       |       not null      |
|          country         |        boolean       |       not null      |
|          country         |        boolean       |       not null      |
|          country         |        boolean       |       not null      |
|          country         |        boolean       |       not null      |
