Assumptions:

* Spring + Spring MVC is used as a backbone
* Protobuf is used as REST model definition
* Jackson is used to transform protobuf to JSON and vice versa
* Text is encoded using UTF-8 if otherwise is not specified explicitly
* Jetty is used as a servlet container
* One and only one application is deployed in that servlet container at a time
* NO CONTEXT PATHS! Web application programmer can (and should) assume that context path is never used to expose application REST interface.