CS 465 Travlr Getaways- Full-Stack Web Application
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Travlr Getaways is a full-stack MEAN (MongoDB, Express, Angular, Node.js) web application featuring a public facing customer travel portal and a secured administrative dashboard for managing trip listings.

Architecture
In building Travlr Getaways, I worked across traditional server-rendered views using Express/Handlebars HTML and a modern client-side Angular Single Page Application (SPA):
>>Express HTML (Server Side Rendering with Handlebars): Used for the customer-facing site. Each route request triggers the Express server to fetch data, inject it into Handlebars templates and return a complete HTML page to the browser. While this approach is straightforward and SEO-friendly, every page navigation requires a full server round-trip and page reload.

>>JavaScript and Type Script: Served as the glue across the stack; handling asynchronous API calls, DOM updates, client side routing and data binding.

>>Angular Single-Page Application (SPA): Used for the administrative management interface. Unlike server rendered Express pages, the SPA laods its core shell once and dynamically updates views in the browswer by communicating with the REST API via JSON. This creates a much faster, app like user experience when adding, editing or deleting trip listings without reloading the entire page.

MongoDB was selected due to its flexibility, JSON-like document model (BSON) maps naturally to JavaScript/TypeScript objects used throughout Node.js, Express and Angular. Rathar than forcing travel packages and user records into a rigid relational tables and joins, MongoDB stores trip details (such as code, name, length and description) as self-contained documents. This streamlines data serilization across the MEAN stack, speeds up schema iteration during development and scales cleanly for read-heavy web workloads.

Functionality
JavaScript is a full programming language capable of holding variables, functions, logic and runtime objects, whereas JSON (JavaScript Object Notation) is a lightweight, language independent, text-based data interchagne format with strict syntax rules (such as double-quoted keys and no executable methods.)

JSON acts as the universal translator connecting every layer of the MEAN stack:
>> MongoDB stores records in BSON, which Mongoose models convert directly into JavaScript objects.

>> Express/Node.Js serializes those objects into JSON payloads returned by RESTful API endpoints.

>> Angular parses incoming JSON responses back into strongly typed TypeScript/JavaScript models to render dynamicall in the UI and to send updated form of inputs back to the API as JSON.

Through out development, I refactored the application across multiple iterations to remove duplication and seperate concerns:
>>Decoupling Static Data into MongoDB and Mongoose: Early prototypes relied on static JSON files and hardcoded templates; refactoring data access into Mongoose schemas and Express controllers centralized database queries and enabled live CRUD persistence.

>>Centralizing Angular API and Auth Services: Moving HTTP calls and JWT token management out of individual components into dedicated Angular services (TripDataService and AuthenticationService) removed repetitive request logic and standardized error handling and authorization headers.

>>Reusable UI Components: Breaking the admin portal into modular components (such as individual trip cards, navigation bars and add/edit forms) keeps the codebase DRY (Don't Repeat Yourself), ensuring visaul and behavioral consistency across views, isolates bugs and makes adding new features significantly faster.

Testing
In a RESTful full-stack application, HTTP methods (GET, POST, PUT, DELETE) define the action being performed on specific API endpoints (such as /api/trips or /api/trips/:tripCode). Testing these endpoints requires verifying that public read operations (POST, PUT, DELETE) properly validates payloads and persist updates.

Adding authentication and authorization layers (such as Passport.js and JSON Web Tokens) introduces significant testing complexity:
>> Protected administrative endpoints can no longer be tested in isolation with simple unauthenticated requests; test must simulate logging in, capturing a valid signed JWT and attaching it as a Bearer token in the Authorization header.
>> Testing also has to verify negative security cases; confirming that missing, malformed or expired tokens are properly rejected with 401 Unauthorized responses rather than exposing administrative mutations.

Reflection
Completing CS 465 gave me end-to-end ownership of a modern full-stack application, bridging the gap between backend data modeling, API security and responsive frontend engineering. Through this project, I strengthened practical skills in RESTful API design with Node.js and Express, NoSQL schema modeling with MongoDB/Mongoose, component base SPA architecture in Angular, token based authentication (JWT/Passport) and API endpoint testing. Being able to trace data and security rules all the way from a database document to a protected user interface makes me a much stronger, well rounded candidate for software development and technical support/IT engineering roles.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
