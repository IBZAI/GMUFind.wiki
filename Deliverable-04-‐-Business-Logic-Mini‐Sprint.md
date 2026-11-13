**FINAL SPRINT BUILD:** The completed implementation for this deliverable/sprint is in https://github.com/IBZAI/GMUFind/tree/final-deliverable-4

## Change Log
For the fourth deliverable (November 10th), we started changing GMUFind from using browser session storage (for the sake of concept proof) to a layered design with a user interface, an Express application layer, and SQLite database storage. This change was made to meet the requirements of Deliverable 04 for server business logic and a database. 

We added an Express server for submitting and retrieving item reports. The server checks that the required fields are filled before accepting a report. We also connected the "Browse Items" page to retrieve item reports from said server. The item reports are then stored with SQLite and remain available even after restarting the server.

To accomplish this, we divided the implementation into backend server setup, database storage, item report functionality, and "Browse Items" functionality.

## Technology Used
We used HTML to structure the "Browse Items" page and report form, CSS for colors, style, and formatting. JavaScript handles item reports, requests to server, and displaying item reports. 

Node.js runs the backend, and Express is the server and handles GET and POST requests through /api/items. The server also checks required fields before accepting item reports. SQLite serves as database storage so reports remain available even after restarts.

Of course, GitHub was used to manage changes, work on separate branches, and combine our individual work to create our final product for this deliverable.

## Contributions and Design Decisions
* **Idris:** Developed the Express server, established GET and POST routes, and checks for the required fields. We chose Express because it works with our existing JavaScript code and provides the best/easiest way to handle/work with the APIs and verify reports on the server. We chose SQLite because it saves reports permanently in a local database file without requiring a separate databases and meeting the requirements of this deliverable. Also made it easy to set up and test.

**Design Diagrams:** https://github.com/IBZAI/GMUFind/tree/final-deliverable-4/docs/diagrams/idris

**Source Code:** https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/server.js 50% and https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/web/script.js 10% (merge integration)

* **Rikin:** Connected the report form to the Express backend through POST /api/items. Implemented collecting entered item details, reading uploaded photos, and redirecting users to the "Browse Items" page after a successful submission.

**Design Diagrams:** https://github.com/IBZAI/GMUFind/tree/final-deliverable-4/docs/diagrams/rikin

**Source Code:** https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/web/script.js 45%

* **Edison:** Integrated SQLite storage, created the items table, and created queries to save and retrieve reports so that they stay after the server restarts.

**Design Diagrams:** https://github.com/IBZAI/GMUFind/tree/final-deliverable-4/docs/diagrams/edison

**Source Code:** https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/server.js 50%

* **Ajay:** Connected Browse Items to Express through GET /api/items. Created itemService.js to retrieve reports from the backend.

**Design Diagrams:** https://github.com/IBZAI/GMUFind/tree/final-deliverable-4/docs/diagrams/ajay

**Source Code:** https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/web/itemService.js 100% and https://github.com/IBZAI/GMUFind/blob/final-deliverable-4/web/script.js 45%

## Software Reuse
We reused the HTML and CSS from our first sprint (Deliverable 03). This includes the header, navigation, report form, and "Browse Items" page card. These components were all developed by our team (Idris, Rikin, Edison, and Ajay).

Reusing these components was beneficial as it reduced the amount of code we needed to write for this deliverable and let us focus on the backend by adapting the preexisting JavaScript to communicate with Express and replace session storage with SQLite. 