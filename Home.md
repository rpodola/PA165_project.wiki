Welcome to the PA165_project wiki!

Goal of this project is develop a system for recording of sports activities and calculation of calories burned. It is a team project of the PA165 subject consisting of 4 members.

Releasing of the project will consists of 3 milestones. First milestone will be released on 30.10., second on 27.11 and the last on on 18.12. Releasing of every milestone should follow certain requirements.

# Project description

# Requirements for 1st milestone
* the project wiki with project description, a use case diagram and a class diagram for the entity classes. There will be at least two user roles in the use case diagram. Associations between entities will be present in the class diagram.  
* create 4 entity classes for your project.
* create a DAO layer interface (with proper javadoc).
* create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint).
* create unit tests for DAO classes (use in-memory database).

# General requirements
Every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A). In every class there will  be javadoc @author with the name of the class author. Also you must commit into Git only the changes that you made yourself. If you commit on behalf of somebody else this will not be regarded as his work!

Each individually implemented part should be unite by using pull requests.

The project will be built using maven, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line.