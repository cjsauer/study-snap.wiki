### Course
* university : String
* title : String
* creator : String (id of user)
* admins : String\[ \] (ids of users)
* deck : String (id of deck)

### Deck
* flashcards : String \[ \] (ids of flashcards)

### Flashcard
* question : String
* correct_response : Int
* responses : Object { id : Int, text : String } \[ \]
* creator : String (id of user)
* rating : Int