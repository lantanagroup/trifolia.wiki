## Unit Tests

.NET unit tests are located in the Trifolia.Test assembly.
A semi-complicated class is used to mock the database layer called MockObjectRepository.
MockObjectRepository is an in-memory equiv. to the database. As tests are built, some functionality needs to be added.
The Moq package/library is used to mock up the DbSet collections within the MockObjectRepository class.
The MockObjectRepository implements IObjectRepository so that classes can be instantiated with a MockObjectRepository instead of a TrifoliaDatabase class.

## REST Testing

A SOAP UI project exists in the REST.Test directory. The project was created using the WADL produced by /api/Help/Wadl.
Test cases are setup for various scenarios that run the REST operations on an installation of Trifolia. The test cases perform assertions to ensure that the response from the REST API is correct.
Test cases that create data should also destroy the data so that the test case can be repeated.