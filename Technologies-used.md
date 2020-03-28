For the frontend app:
* React
* Redux
  * Use Normalizr to normalize state
* Hateoas or GraphQL
* Clean architecture
  React component libraries should be encapsulated and separated behind my custom components so that they could be easily replaced. (not too much unnecessary work?)
* Jest for testing
* JSS for styling?

For backend:
* Kotlin
* Swagger for documentation
* Ktor?
* Clean architecture
* Junit, Mockito

For data:
* NoSQL or a mix of SQL and NoSQL ?

Server hosting:
* AWS (?)

Requirements:
* Cucumber for acceptance tests and specification
* Cypress ?

Other ideas:
* For things that might repeat on both the server and the client (e.g. validation?), write a separate kotlin module that would compile code to both Java and Javascript.
* Use DDD