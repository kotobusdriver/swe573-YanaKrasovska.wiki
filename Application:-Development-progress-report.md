### Scope of work completed

According to the communicated project plan, the MVP milestone has the following scope: 
![image](https://github.com/kotobusdriver/swe573-YanaKrasovska/assets/142172434/8e1d99a2-fdaf-4d82-bfdb-137c527f7017)
![image](https://github.com/kotobusdriver/swe573-YanaKrasovska/assets/142172434/a6a68015-9294-4a6d-9593-78027054cfe9)
This corresponds to the requirements III.1, IV.1, V.3, VII.A.1, VIII.B.1, 

### Infrastructure and design
The system architecture contains three main parts: web UI, backend, and database. The web UI is a React-based Node.js served project; the backend is a Spring Boot application developed with Java, and the database is a Postgres database. 
Implementation. Backend is using a layered architecture staring from REST controllers that accept requests from the UI, going thru workflows to execute use cases. Workflows delegate database-related operations to the repositories layer that enable database persistence. Reusable functionalities are handled by Service classes. For an example of the calls flow and sequence diagram modelled on scenario 1, see the below chart:

![Scenario01_SequenceDoagram_CreateCommunity](https://github.com/kotobusdriver/swe573-YanaKrasovska/assets/142172434/4592100f-d626-431e-87e1-678728ad30cc)


### Implementation reflections

In the beginning, the DB schema was generated automatically by Hibernate everytime the backend was restarted which caused test data loss on the application restart. In addition to this issue, the automatically generated schema was too confusing and superfluous (had unnecessary tables). As an alternative, Flyway library is used for DB schema creation and migration. Flyway accepts a developer-generated DDL scripts to create schema tables. After switching to Flyway, the automatic Hibernate schema generation was turned off by modifying Spring’s application.properties files. 
Frontend React.js library is used for a components-based single-page application that runs in the browser. The UI is using HTML, JavaScript, and CSS as main technologies. The web-application is served by Node.js.
Implementation challenges. The post template definition constituted a major challenge that was solved by the following approach. At the time of creation of a community user provides a list of field definitions that will be used to define fields in the community post template. Each field definition contains information about the name of the field to display to the users, the type of the data that this field contains, and the optionality of the field for the post. Every time a new post is created, the definitions for the associated fields are validated with the provided user input. In the UI part, the dynamic nature of community posts required a dynamic rendering of UI components for fields based on the fields type. This required special logic (implemented by using switch cases) in both post creation components and rendering post components. 
![image](https://github.com/kotobusdriver/swe573-YanaKrasovska/assets/142172434/fc51ef36-a617-4ee9-976f-264291997581)

Another challenge was the file upload/download for community posts. For this functionality, an endpoint to upload files in the backend was implemented; it accepts multipart form data from the UI which is the standard way to upload files. Download files endpoint returns a file as a Resource with http headers for the UI. The storage for the uploaded files is chosen as a local folder in the files system for the backend. The UI creates a random UUID to append to the filename to ensure unique file naming.
Another challenge was to make the UI remember the registered and loggedin user information across different UI pages. For this, local storage mechanism for browsers is used in conjunction with the context mechanism in React. 

### Management decisions
The initial decision to implement this project following the test-driven development approach was abandoned when it became clear that test-driven development is taking a lot of time.
Due to complexity and time-consuming nature of CSS styling, the UI side of the application is reduced to the minimum. 
The main requirement for a community to have a custom post template was implemented with a reduced scope, more specifically, by allowing to customize the default community post template only once before the completion of the community creation process.

### Midcourse interventions

Due to the time constraint, the access control and account management features are reduced to the minimum of the login and registration: currently, a user cannot change his/her account details, password strength is not enforced. 
With less than one month left until the delivery of the final product, there is a need to descope the project to meet the minimum customer requirements. Going forward, the requirements that will be implemented until May 13 include: sign up for public communities (III.A.1-2) and search for public communities (IX.B.Basic Search 1).
