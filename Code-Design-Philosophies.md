# Code Design Philosophies

## Table of Contents
1. [Database / Query Layer](#1-database--query-layer)
2. [Server Route Layer](#2-server-route-layer)
3. [Client Request Layer](#3-client-request-layer)
4. [User Interface Layer](#4-user-interface-layer)
5. [Functions](#5-functions)
6. [Tests](#6-tests)
7. [TypeScript](#7-typescript)

## 1. Database / Query Layer
### Responsibilities
Handling storage and retrieval of data to and from the database.

### Philosophy
- Query functions are short.
- Query functions do not validate input.

## 2. Server Route Layer
### Responsibilities
Business logic and input validation.

### Philosophy
- Server routes should use bullet-proof input validation.
- Server routes should handle any logic that is not sending or retrieving data to or from the database.

## 3. Client Request Layer
### Responsibilities
Handling the exchange of data between the user interface and the server.

### Philosophy
- Similar to query functions, request functions are short.
- Request functions do not validate data.

## 4. User Interface Layer
### Responsibilities
Displaying, validating, and light manipulation of data.

### Philosophy
- User interface components validate input in an informative way to the user.
- User interface components store user data in the app provider.
- User interface components store page-specific data in a local state.
- User interface components may do some data manipulation to generate inferred data.

## 5. Functions
### Philosophy
- Functions should follow the Single Responsibility Principle (SRP).
- Functions should be DRY (Don't Repeat Yourself).
- Functions should aim to have no comments except where complex or unintuitive design decisions were made.
- Functions should, to the best of their ability, read like a story.

## 6. Tests
### Philosophy
 - The UI layer does not require unit testing. This decision is based on the tediousness of UI test implementation and the readily apparent nature of most UI errors.
 - Files like server.ts are exempt from unit testing. These files primarily make external module function calls and have minimal internal functionality.
 - While aiming for 100% test coverage is encouraged, it's essential that tests are meaningful and genuinely contribute to the code's robustness.

## 7. TypeScript
### Philosophy
- TypeScript interfaces should be defined for all data structures.
- API response interfaces should be built in request functions using the data structure interfaces.
- Making TypeScript interfaces for working with third-party libraries is acceptable.
- Extending the data structure interfaces for ease of use in guaranteed situations is acceptable.
