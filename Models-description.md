## Models overview
There are quite a few models in the project at the moment:
* User
* Category
* Test
* Question
* Answer
### User

### Category
### Test
### Question
### Answer

## Connections
There are certain connections between the entities listed above, which could be denoted as follows:

Tests [0..n] - [1..1] Category  
Test [1..1] - [0..n] Questions  
Question [1..1] - [0..n] Answers  
Tests [0..n] - [0..n] Users (taking test)  
Tests [0..n] - [1..1] User (author)  