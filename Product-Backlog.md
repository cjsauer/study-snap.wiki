## Problem Statement

Available study tools are complicated and inconvenient for Pharmacy students. The future is now, studying should be fun and interactive!

We are blending quizlet and trivia crack together to create "Study Snap", a collaborative and interactive way to study course materials with your friends and instructors. While trivia crack is a great way to challenge your trivia knowledge against your friends, the material is all over the place and it would be great if that could be narrowed to a topic.

## Background Information

The Purdue University College of Pharmacy brought this idea to the Purdue University Computer Science department. The Study Snap team then agreed that this was well within the range of their abilities, so they decided to tackle the problem.

This application recieves it's inspiration from both Trivia Crack and Quizlet. We intend to emulate a combined functionality of both of these.

We discussed developing a standalone mobile app, although our preference and development experience pointed us to creating a responsive web app. While a mobile app could be the future of Study Snap, developing a web app is fast and simple.

## Requirements

### Functional

##### Guests should be able to
* Log in with Facebook
* Search for courses
* View courses and flashcards

##### Users should be able to
* Log out
* Create a course
* Make flashcards within a course
* Edit their own flashcards
* Practice answering flashcards
* Track improvement (if time allows)
* Challenge a friend to a study duel

##### Course admins should be able to
* Edit course properties/details of their course
* Edit all flashcards within their course

### Non-Functional

##### The app must
* Load quickly (within 10 seconds) on a reasonable internet connection
* Be responsive. Changes to a course/flashcard/etc should be seen without a page refresh
* Persist state. Courses, flashcards, etc must remain in a database.
* Provide a comfortable, responsive experience on a mobile device (iPhone, Android, iPad, etc)
* Be testable automatically through integration and acceptance tests. 