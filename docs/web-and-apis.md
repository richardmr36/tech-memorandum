# Web & APIs


## API
An API is a set of features and rules that exist inside a software program enabling interaction between the software and other items, such as other software or hardware.


## Web Service
A web service is a standard platform that provides interoperability between networked applications.


## URI, URL, and URN

- **URI (Universal Resource Identifier)** — A compact sequence of characters that provides a simple and extensible means for identifying an abstract or physical resource.
- **URL (Universal Resource Locator)** — A subset of the URI. The URL not only identifies a resource but also explains how to access it by providing an explicit method like HTTP or FTP. _All URLs are URIs, but not all URIs are URLs._
- **URN (Universal Resource Name)** — Identifies the name or resource without its location.

```
http://website.com/author/sample.html#posts  →  URI
http://website.com/author/sample.html        →  URL
website.com/author/sample.html#posts         →  URN
```


## REST (Representational State Transfer)
REST is an IPC mechanism that (almost always) uses HTTP. It provides a set of architectural constraints that emphasizes scalability of component interactions, generality of interfaces, independent deployment of components, and intermediary components to reduce interaction latency, enforce security, and encapsulate legacy systems.

!!! info
    REST isn't a specific technology — it's a data architecture and design methodology that produces predictable outputs by receiving standard methods (verbs) and returning structured data (JSON or XML), called the **resource**.

### Six Constraints of REST

| # | Constraint | Description |
|---|-----------|-------------|
| 1 | **Client-Server** | Client manages UI; server manages data storage |
| 2 | **Statelessness** | No client session state stored on server between requests |
| 3 | **Cacheability** | All responses must be clearly marked as cacheable or non-cacheable |
| 4 | **Layered System** | Client can't know if it's talking to the server directly or an intermediary |
| 5 | **Code on Demand** | Servers may send executable code (e.g., JavaScript) to clients |
| 6 | **Uniform Interface** | Resource ID in requests, manipulation via representations, self-descriptive messages, HATEOAS |

### RESTful API
When a REST service runs on the web over HTTP, we call it a **RESTful API**. If a service meets all six constraints, it is RESTful.

### Resource vs. Representation
- The **resource** is whatever data sits at the location being pointed at.
- The **representation** is the literal data received when accessing that resource.


## WSDL (Web Services Description Language)
WSDL is an XML document that describes a Web service. It specifies the location of the service and the operations (or methods) the service exposes.


## Contract First vs. Contract Last

| Style | Approach |
|-------|----------|
| **Contract Last** | Start with Java code; the WSDL is generated from it |
| **Contract First** | Start with the WSDL contract; Java implements it |


## Swagger & OpenAPI Specification (OAS)

- **Swagger** — A toolset and structured approach to create designs, documentation, and code for RESTful APIs. Produces OAS-compliant API definitions that other tools can read to build docs, server stubs, and client SDKs.
- **OpenAPI Specification (OAS)** — A standard, programming-language-agnostic interface description for REST APIs. Provides a machine-readable format for creating metadata that defines RESTful web services.


## JSON (JavaScript Object Notation)
JSON is an open and lightweight text-based standard designed for human-readable data interchange. It provides a way to structure text data using braces and brackets.

- Similar to XML but requires about **30% fewer characters**
- Language-independent, but commonly associated with JavaScript
- Commonly used in **AJAX**-styled web applications
