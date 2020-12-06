## Models overview
There are quite a few models in the project at the moment:
* User
* Category
* Test
* Question
* Answer
### User
Contains information about the users of the service (both authors and 'test takers').
Currently holds only the name of a user.
### Category
At the moment contais only the name of a category.
### Test
Holds the name of a test, links to the corresponding category and to the author of the test (from the users table)
and the difficulty level (non-negative integer).
### Question
Holds the .........
### Answer
### Others
The TestTakingSession model contains...

## Connections
There are certain connections between the entities listed above, which could be denoted as follows:

Tests [0..n] - [1..1] Category  
Test [1..1] - [0..n] Questions  
Question [1..1] - [0..n] Answers  
Tests [0..n] - [0..n] Users (taking test)  
Tests [0..n] - [1..1] User (author)  