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
Holds the text of the question (in the string format) and a reference to a corresponding test.

### Answer
Now holds the text of the answer (in the string format), the flag, if the answer is correct, and a reference to a corresponding question.

### Others
Also, there is a TestTakingSession model, which is a join table (between the Test and the User tables).
At the moment it holds user_id's and corresponding test_id's.

## Connections
There are certain connections between the entities listed above, which could be denoted as follows:

Tests [0..n] - [1..1] Category  
Test [1..1] - [0..n] Questions  
Question [1..1] - [0..n] Answers  
Tests [0..n] - [0..n] Users (taking test)  
Tests [0..n] - [1..1] User (author) 

![Entity relations diagram](images/'TestGuru Schema.png')
