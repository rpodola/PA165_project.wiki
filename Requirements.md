
# Requirements 
## Requirements for 1st milestone
* On the project wiki write a project description, a use case diagram and a class diagram for the entity classes. (In the system will be at least two user roles in the use case diagram. Associations between entities will be present in the class diagram.)
* Create 4 entity classes for your project.
* Create a DAO layer interface (with proper javadoc).
* Create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint).
* Create unit tests for DAO classes (use in-memory database).

## Requirements for 2nd milestone
* Implement Facade layer interfaces and implementations.
* Implement at least 2 non-trivial business functions on Service Layer.
* All the classes must be wired via dependency injection. Your service objects should obtain an instance of the EntityManager that way;
* All the facade interfaces must not reference entities, but Transfer Objects only;
* All service interfaces must reference only entities, not Data Transfer Objects;
* Facade layer is used to drive transactions;
* Make sure that DataAccessException or its subclass is thrown in case of any exception on a the DAO layer;
* Implement simple unit tests for facade layer. Just one simple test per method is enough. This is mainly so that it’s easy to verify the Facade layer works;
* There must be extensive unit tests for the service layer (particularly for your 2 business functions) and all the tests of service layer must use Mock DAO objects;

## General requirements
* Every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A). In every class there will  be javadoc @author with the name of the class author. Also every developer must commit into Git only the changes that he made himself!
* Each individually implemented part should be unite by using pull requests.
* The project will be built using `maven`, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line.