Database Schema

![Database schema image](https://github.com/cygnus33065/DeckTech/blob/main/2021-03-30%2012_57_31-DeckTech%20-%20dbdiagram.io.png)


# `USERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| id | Integer| Pk, not null   |
| username | varchar | not null, unique |
| hashedPassword | varchar | not Null|
<br>

* Sequelize `hasMany` `Decks` association

# `Decks`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| id      |    Integer   |   Pk, not null  |
| name      |    varchar(60)   |  not null  |
| commander_id     |    Integer   | not null  |
| user_id     |    Integer   | not null  |
<br>

* Sequelize `belongsTo` `Users` association
* Sequelize `hasOne` `Comments` association
* Sequelize `belongsToMany` `Cards` through `DeckCards` as `deck_id` association

# `Cards`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| id      |    Integer   |   Pk, not null  |
| name      |    varchar(100)   |  not null  |
| image_url      |    varchar(256)   |  not null  |
| mana_value      |    Integer   |  not null  |
| commander      |    boolean   |  not null  |
| gatherer      |    varchar(100)   |  not null  |
| color_identity      |    array   |  not null  |
| type      |    array   |  not null  |
| isLegal      |    boolean  |  not null  |
<br>

* Sequelize `belongsToMany` `Decks` through `DeckCards` as `card_id` association
* Sequelize `belongsTo` `Decks` association as `commander_id`

# `DeckCards`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| id      |    Integer   |   Pk, not null  |
| deck_id      |    Integer   |  not null  |
| card_id      |    Integer   |  not null  |

* Sequelize `hasMany` `Decks` association
* Sequelize `hasMany` `Cards` association
