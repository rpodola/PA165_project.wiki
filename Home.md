Welcome to the PA165_project wiki!

Goal of this project is develop a system for recording of sports activities and calculation of calories burned. It is a team project of the PA165 subject consisting of 4 members. A more detailed description can be found in the [Project description](https://github.com/rpodola/PA165_project/wiki/Home/_edit#project-description) paragraph. 

Releasing of the project will consists of 3 milestones. First milestone will be released on 30.10., second on 27.11 and the last one on 18.12. Releasing of every milestone should follow certain [requirements](https://github.com/rpodola/PA165_project/wiki/Home/_edit#requirements). 

# Project description

# Requirements 
## Requirements for 1st milestone
* On the project wiki write a project description, a use case diagram and a class diagram for the entity classes. (In the system will be at least two user roles in the use case diagram. Associations between entities will be present in the class diagram.)
* Create 4 entity classes for your project.
* Create a DAO layer interface (with proper javadoc).
* Create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint).
* Create unit tests for DAO classes (use in-memory database).

## General requirements
* Every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A). In every class there will  be javadoc @author with the name of the class author. Also every developer must commit into Git only the changes that he made himself!
* Each individually implemented part should be unite by using pull requests.
* The project will be built using `maven`, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line.