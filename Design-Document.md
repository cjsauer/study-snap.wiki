# Design Document

*CS 490 Summer Senior Design - Calvin Sauer and Elliot Mantock*

## Purpose

Study Snap is a competetive flashcard community. Users are able to create and join courses, inside which they can create flashcards. Flashcards include a question along with 4 multiple choice responses, one of which is correct. Flashcards are collaborative; anyone can create and view them to promote a growing community of study material. Within a course, users can challenge one another to a "study off". Once a challenge has been started, each user will be given the same
5 flashcards to answer. The user with more correct responses is awarded 5 points within the course, a tie results in both users being awarded 3 points, and losing earns you 1 point. Users are then ranked on the course ladder. 

With this system in place, we are hoping to discover whether competetive software is beneficial to a student's learning. 

## Design Outline

Given the real-time nature of the system, we have opted to use a single page web application to deliver the experience. Within this domain of web development, we found the Meteor framework to be a great solution. There are many single page web app frameworks available, but Meteor offers a feature known as "data on the wire" through the Distributed Data Protocol (DDP). DDP allows for fetching structured data from the server, and then receiving *live updates* when that data
changes. In the case of Study Snap, what this means is, for example, if someone creates a flashcard within a course, that update will be pushed live to every other client currently online. We decided this to be a crucial, non-functional requirement of the app, and so Meteor became an obvious choice. Below is an outline of the app components. 

### Components

Meteor is built on the Node javascript framework which is how it achieves great performance, and the ability to use one language everywhere: JavaScript. Its take on the client/server architecture is rather interesting because they aren't necassarly separate entities in the usual sense. In Meteor, code is shared between the client and server by default. If I write a JavaScript file, it is automatically available on both the client and server. (See the diagram below)

As hinted to above, Meteor transmits *data on the wire*. The server does *not* send HTML to the client; it sends *data* and let's the client render it however it likes. The data sent by the server is what makes up the components of the system, which are described below.

/------------------------------------------------------------------
(TODO: Create a diagram of the structure of a Meteor application)
/------------------------------------------------------------------

#### Templates

*Views that update automatically when data changes. Uses the Blaze Templating engine.*

#### Collections

*Stores persistent data using MongoDB. Data saved into a collection is immediately pushed to all clients.*

#### Publications/Subscriptions

*Sync data between the server and client. Browsers running the app are equipped with a "mini-mongo" instance, which is basically a cache of all data that the client is subscribed to on the server.*

#### Accounts
*Authenticate and identify users using Facebook login.*

#### Packages

*Pluggable components for extending Meteor*

## Design Issues

We were faced with multiple issues when designing a solution to Study Snap. Below are both functional and non-functional issues encountered and solved. 

### Functional Issues

#### Third party Flashcard Tools

*A user should be able to create and view flashcards*

When faced with this functional requirement, we considered a couple third party flashcard solutions as well as designing our own: 

* Quizlet API
* Study Blue
* In-house solution

Quizlet and Study Blue are two rather similar products; both are web applications designed to be flashcard communitites (in the same vein as Study Snap, but without the competetive nature). Users on both sites are able to create decks of flashcards in much the same way as we were aspiring to do, so we researched what was available as far as interfacing with these systems. 

Study Blue is without any formal API, so we quickly ruled it out as an option. 

Quizlet does have a public API to access its components externally. In fact, it's rather well done. The problem we ran into was that Quizlet does not treat flashcards as a collaborative unit. Flashcards are owned by individual users, and thus it would be very difficult for us to simulate the collaborative environment required by Study Snap. We considered using a single "master" account to access the API, but it seemed like a "hack" and not the intended use of the Quizlet API. 

After expiring all other options, we decided that rolling our own flashcard solution would afford both maximum flexibility as well as fit our exact requirements. Upon estimating cost, we found it to be a simple enough undertaking to be completed on schedule. 

#### Authentication and User Discovery

*A user should be able to log in

*A user should be able to find other students to challenge

In considering authentication, we had a few options:

+ Username and password
+ Facebook login
+ Google login

We opted into Facebook login for multiple reasons. First, Meteor makes Facebook login incredibly simple, and we had it setup within 10 minutes. This was a huge productivity boost. Second, Facebook is an application that the majority of students are likely to have. We want to lower the barrier of entry to literally clicking a button and being logged in. No passwords, no fuss. This is in part why we do not opt for option 1. Lastly, Facebook comes with an amazing API for finding friends that also use Study Snap. This has not been implemented in the prototype, but we want to keep the option viable for future development. 

Google login arguably does all these things, and is just as easy to set up in Meteor. In truth, we could allow for Google login alongside Facebook rather simply, but being a prototype, we decided to stick with just one login method for the time being. If users end up needing more login options, we can quickly deliver. 

### Non-Functional Issues

####  Automated Testing Problems

One of our goals as a non-functional requirement for Study Snap was to have it be automatically testable. Unfortunately, the testing scene for the Meteor framework is still very young and under development; a side-effect of using a cutting edge framework. We found current solutions to be buggy and unwieldy. Upon weighing the cost of improving current solutions (they are open source), we decided it was *well* outside the scope of this summer. Furthermore, Study Snap is a prototype to be
used in a private testing environment, *not* to be put into public production. With this in mind, we proceeded to nix this requirement. 

#### Empty courses

In building Study Snap, we quickly realized that if there aren't enough flashcards in a course, challenging your friends would become rather dull as you'd probably see the same questions over and over. To work, a Study Snap course requires a plethora of flashcards, otherwise there will be nothing to study!

We've placed the burden of creating study material onto the community of users, meaning the students need to create it. We are unsure whether students will be motivated enough to do this on their own. In the future, we may award points for creating flashcards. Given the competetive nature of the app, this may motivate users to keep things fresh and continue creating material throughout a semester.

## Design Details

### Detailed Component Design

Because we've chosen to use the Meteor framework, we are not taking a classical "object oriented" approach to development. Instead, we will break down each feature into its respective Meteor components described above. 

#### Application

Some of our components are not specific to any one feature, but are app-wide. They are included here.

##### Client and server

+ `Router` - This is a third party package that aids in routing URLs to specific templates descried below.

##### Client

+ `Layout template` - The overall html of the site. All other templates are included within this one
+ `Navigation template` - The navigation bar at the top of the layout.
..+ Autocompletion - A helper within the navigation bar that configures the autocompleter package (described below)
+ `Loading template` - Available for when some data is not quite ready yet. Implemented as a spinner graphic.

#### Courses

These components are specific to the functional requirements regarding the creation and viewing of courses.

##### Client and server
+ `Course collection` - The Mongodb collection for Course data (see the (model information)[https://github.com/cjsauer/study-snap/wiki/Models] page for more information on collections)

##### Client
+ `New Course template` - Includes a form for creating new courses
..+ `New Course helpers` - Includes methods for redirecting to the newly created course upon successful creation
+ `Show Course template` - The HTML for displaying a course. It renders the flashcard grid described below. 
+ `Leaderboard template` - Includes the HTML for displaying a list of users sorted by points within a course

##### Server

+ `Course publication` - Publishes public data for courses to the client
+ `Course permissions` - Configures the security options for Courses

#### Flashcards

These components are specific to the functional requirements regarding the creation and viewing of flashcards.

##### Client and server

+ `Flashcard collection` - The Mongodb collection for Flashcard data

##### Client
+ `Flashcard template` - Contains HTML for displaying a *single* flashcard including the question and responses
..+ `Flashcard helpers` - The logic and event listeners for flipping a flashcard over, and outlining the correct response
+ `New Flashcard template` - The form for creating a new flashcard
..+ Note that this template shares helpers defined in `Flashcard helpers` for things like flipping
+ `List Flashcards template` - Using the above templates, this template renders *all* flashcards for a course in a grid format
..+ `List Flashcards helpers` - Sets up a subscription to the Flashcard collection

##### Server

+ `Flashcard publication` - Publishes public all flashcard data for flashcards within *a specific course*
+ `Flashcard permissions` - Configures the security options for Flashcards

#### Accounts

+ `Accounts package` - Authentication and authorization are completely provided by the Meteor framework. It "just works".

#### Challenges

(TODO: Describe the challenge feature here)

/------------------------------------------------------------------
(TODO: Create a diagram of the structure of *our specific* Meteor application in the same format as the one above)
/------------------------------------------------------------------

### Sequence Diagrams

[Course creation diagram](https://docs.google.com/drawings/d/1ztZlCwLH_A9nnhcEOXP19r2s4ArdFPRMk6OpvvFMB8Y/edit?usp=sharing)

[Course search diagram](https://docs.google.com/drawings/d/1k_i8jHaTSYXVjxk7SFlaYSXJMhxTjbftpiRr8LJ0sms/edit?usp=sharing)

[Flashcard creation diagram](https://docs.google.com/drawings/d/11m2xqB4CcWbAO7UjOChCRwkk3qO0Bkk_Ib4CpOQy_nc/edit?usp=sharing). You can see here an example of optimistic UI provided by Meteor.

[Flashcard viewing/studying diagram](https://docs.google.com/drawings/d/1N7hJfGbIxRqx2OnHYOnZinVjrHseHy7wjaVvVueqvuI/edit?usp=sharing).

[Join course diagram](https://docs.google.com/drawings/d/1jjfevDIqieSyOOqEm2zPOO-070ctSOYBTKKkmhJNQe8/edit?usp=sharing). Note that the 'leave course' feature is exactly the same as this diagram, just with the word 'join' replaced with 'leave'.

(TODO: Add the challenge sequence diagram here)

### UI Mockups

Our UI mockups are created and hosted by [Mocking Bird](https://gomockingbird.com/mockingbird/#ay6dj7f/mBiAW).
