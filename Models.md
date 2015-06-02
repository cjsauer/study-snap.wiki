### Course
* university : String
* title : String
* creator : Int (id of user)
* admins : Int\[\] (ids of users)
* deck : Int (id of deck)

### Deck
* id : Int
* cards : Array

### Flashcard
* question : String
* answer : Int
* responses : Object { id : Int, text : String }
* creator : Int (id of user)
* rating : Int