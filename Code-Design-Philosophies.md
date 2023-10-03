# Market Mock's Design Philosophies

Welcome to the guide on Market Mock's design philosophies. This wiki serves as a comprehensive overview of our design principles across different layers of our full-stack React, Node, TypeScript, and Jest project. As we continually strive for excellence, this guide ensures our engineers remain aligned with our core principles.

## Table of Contents
1. [Database / Query Layer](#database-query-layer)
2. [Server Route Layer](#server-route-layer)
3. [Client Request Layer](#client-request-layer)
4. [User Interface Layer](#user-interface-layer)
5. [Functions](#functions)
6. [Tests](#tests)
7. [TypeScript](#typescript)

## 1. Database / Query Layer
### Responsibilities:
Handling storage and retrieval of data to and from the database.

### Philosophy:
- Query functions are short.
- Query functions do not validate input.

## 2. Server Route Layer
### Responsibilities:
Business logic and input validation.

### Philosophy:
- Server routes should use bullet-proof input validation.
- Server routes should handle any logic that is not sending or retrieving data to or from the database.

## 3. Client Request Layer
### Responsibilities:
Handling the exchange of data between the user interface and the server.

### Philosophy:
- Similar to query functions, request functions are short.
- Request functions do not validate data.

## 4. User Interface Layer
### Responsibilities:
Displaying, validating, and light manipulation of data.

### Philosophy:
- User interface components validate input in an informative way to the user.
- User interface components store user data in the app provider.
- User interface components store page-specific data in a local state.
- User interface components may do some data manipulation to generate inferred data.

## 5. Functions
### Philosophy:
- Functions should follow the Single Responsibility Principle (SRP).
- Functions should be DRY (Don't Repeat Yourself).
- Functions should aim to have no comments except where complex or unintuitive design decisions were made.
- Functions should, to the best of their ability, read like a story.

## 6. Tests
### Philosophy:
TBD

## 7. TypeScript
### Philosophy:
- TypeScript interfaces or types should be defined for all data structures.
- API response interfaces should be built in request functions using the data structure models.
- TypeScript interfaces for working with third-party libraries is acceptable.
