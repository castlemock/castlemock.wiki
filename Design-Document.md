## Table Of Content

- [Introduction](#introduction)
- [Technology](#technology)
- [Architecture](#architecture)
- [Core](#core)
- [Repository](#repository)
- [Web](#web)
- [App](#app)
- [Deploy](#deploy)
- [Services and ServiceProcessor](#services-and-ServiceProcessor)
- [Code style](#code-style)

## Introduction

**Castle Mock** can create mocked services based on WSDL, WADL, Swagger and RAML definition files. The web-services defined within the files will be mocked automatically by **Castle Mock**. Once the mocks for the web-services are created, they can be configured to mock the service or forward the request to the original endpoint. The response from the forwarded requests can be recorded automatically and used to create new mocked responses. Use **Castle Mock** to mock out RESTful APIs and SOAP web services for testing purposes for when either performing system or integration tests. 

## Technology

* Java 11+
* Spring Boot 2
* Apache Tomcat / Jetty
* Antlr
* JSP (Planned to be replaced with React)

## Architecture
**Castle Mock** has five components: Core, Repository, Web, App, Deploy. Each component is responsible for their respective area. Each component is also often divided into separate inner components that handles different mocking types, such as REST and SOAP. **Castle Mock** officially only supports REST and SOAP. However, there is nothing that says that it could not support other types in the future, such as LDAP, OAuth 2.0 or GraphQL. For that reason, **Castle Mock's** components are divided into two groups: Core/Basis and Mock. The Core/Basis components are required for the foundation and base of **Castle Mock** to function. The Mock components are designed and developed separately and mock one type specifically, such as REST or SOAP.

One of the core architecture rules in **Castle Mock** is that everything should be built as a separate building blocks for maximum flexibility. There are three different types of building blocks: 
* **Mocking:** REST, SOAP
* **Persistence:** File, MongoDb
* **Deployment:**, Jetty JAR, Apache Tomcat JAR, Apache Tomcat WAR

![](https://castlemock.com/architecture2.png)

### Core
The Core component contains core models such as Project, Event and User. The component also contains the core service request and response definitions. Common utility classes that are shared between all types of mocking types can also be located here.

### Repository
The Repository component is responsible for persisting all the data, such as the projects and events. The repository has core inner component and separate components for each mocking type. In the Repository component, even the mocking components has inner components for each supported persistence type. **Castle Mock** supports the following persistence types:

* File
* MongoDB

### Web
The Web component is responsible for everything that has to do with consumer interaction. This includes the web interface and REST API. **Castle Mock** is currently built using JSP. However, there are plans to replace JSP with React. The REST API is presented using Swagger and can be access by clicking the REST API link in any **Castle Mock** page on the down-right corner.

### App
The App component is responsible for assembling the Core, Repository and Web component and build a complete application. However, the App component does not specify on how the application should be deployed. That is done by any of the deployment components.

### Deploy
The Deploy component provides different options on how the built application should be deployed. **Castle Mock** supports the following deployment options:

* Jetty: JAR
* Apache Tomcat: JAR, WAR

## Services and ServiceProcessor
**Castle Mock** divides operations and functionalities into separate services. Each service is invoked by using the ServiceProcessor. The ServiceProcessor is responsible for routing to each service class, but also for logging and validation. The main reason for this design approach is to enable authentication on a service level in the future if **Castle Mock** allows plugins. The second reason for this approach is the each service, and its functionality, gets cleanly divided which makes it easier for testing and maintainability.

![](https://castlemock.com/service-processor.png)

### Example

    final ReadSoapMockResponseOutput output = serviceProcessor.process(ReadSoapMockResponseInput.builder()
        .projectId(soapProjectId)
        .portId(soapPortId)
        .operationId(soapOperationId)
        .mockResponseId(soapMockResponseId)
        .build());
    final SoapMockResponse response = output.getMockResponse();

## Code style

### Final
Each variable is declared as a final variable unless they are meant to be modified. The main reason for this is that it becomes clear for other developers on how the the variable is supposed to function.

### Builder pattern
All **Castle Mock's** models should be implemented with a builder pattern and a test builder. This increases the readability for developers and makes it easier to work with. Test builders makes it easier for developers to write test without having to come up with fake test data for each test.