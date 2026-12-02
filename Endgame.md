## Change Log
During the final sprint, we expanded the Browse Items page to support keyword search. The page already loaded found item reports from SQLite through Express. Keyword matching was added on the browse page and displays the relevant posts/reports/items.

## Technology Used
We used HTML to structure the "Browse Items" page and report form, CSS for colors, style, and formatting. JavaScript handles item reports, requests to server, and displaying item reports. It also powers keyword search on the Browse Items page by matching the search text against item types and descriptions and updating the visible cards.

Node.js runs the backend, and Express is the server and handles GET and POST requests through /api/items. The server also checks required fields before accepting item reports. SQLite serves as database storage so reports remain available even after restarts.

Of course, GitHub was used to manage changes, work on separate branches, and combine our individual work to create our final product for this deliverable.