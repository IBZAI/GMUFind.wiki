## Change Log
During the final sprint, we expanded the Browse Items page to support keyword search. The page already loaded found item reports from SQLite through Express. Keyword matching was added on the browse page and displays the relevant posts/reports/items.

While designing the filtering feature, we realized that showing every filter option by default would add visual clutter for students who may not even want/need the filters. We added Item Type and Location Found filters that work together with the keyword search. The filter options appear only when the filter button is clicked on by a student. 

Later in the sprint, we added an AI component to the project using Patriot AI so students could ask about a specific item report or about all currently listed items. We also added an Ask AI Popup where inputted questions are sent to Patriot AI along with relevant item details. The response of the AI appears in the very same popup.

## Technology Used
We used HTML to structure the "Browse Items" page and report form, CSS for colors, style, and formatting. JavaScript handles item reports, requests to server, and displaying item reports. It also powers keyword search on the Browse Items page by matching the search text against item types and descriptions and updating the visible cards.

Node.js runs the backend, and Express is the server and handles GET and POST requests through /api/items. The server also checks required fields before accepting item reports. SQLite serves as database storage so reports remain available even after restarts.

We used Patriot AI to answer questions about listed items. The server sends the student's question along with relevant item details to Patriot AI, and the same popup where the question is inputted, the response from the AI is displayed.

Of course, GitHub was used to manage changes, work on separate branches, and combine our individual work to create our final product for this deliverable.

## Contributions and Design Decisions

### Idris Barakzai - Keyword Search
Added keyword search to Browse Items. The page matches the search text against each report's item type or description and updates the cards/items displayed (keeps updating as the user is typing). If no reports match, the page displays "No matching items."

Created four diagrams illustrating the interface change (specifically on the Browse Items page), sequence diagram regarding the calls, keyword matching item type or description logic, and the overall architecture. 

Source code: https://github.com/IBZAI/GMUFind/tree/keyword-search

Diagrams: https://github.com/IBZAI/GMUFind/tree/ai-service/docs/deliverable-05-diagrams/idris

### Edison Nguyen - Filter Interface (50% of overall Item Filtering feature)
Built and styled the filter panel on the Browse Items page. Added the Filter button that opens and closes the panel, the Item Type and Location Found dropdowns, and the Clear Filters button.

Source code: https://github.com/IBZAI/GMUFind/blob/ai-service/web/index.html, https://github.com/IBZAI/GMUFind/blob/ai-service/web/style.css, https://github.com/IBZAI/GMUFind/blob/ai-service/web/script.js

Diagrams: https://github.com/IBZAI/GMUFind/tree/ai-service/docs/deliverable-05-diagrams/edison

### Rikin Shajeev - Filter Logic (50% of overall Item Filtering feature)
Implemented the filtering logic on Browse Items page. Created the functionality for the Item Type and Location Found dropdowns from saved reports and combined both filters with the existing keyword search. Added logic to Clear Filters as well to reset the applied filters.

Source code: https://github.com/IBZAI/GMUFind/blob/ai-service/web/script.js

Diagrams: https://github.com/IBZAI/GMUFind/tree/ai-service/docs/deliverable-05-diagrams/rikin

### Ajay Sivakumar - Patriot AI Integration
Built the Ask AI interface on Browse Items, including the buttons (button next to filter button, buttons under each listing) and the interface for asking a question. Connected the interface to the server so Patriot AI receives the question with details about the relevant reported item/items.

Source code: https://github.com/IBZAI/GMUFind/blob/ai-service/web/index.html, https://github.com/IBZAI/GMUFind/blob/ai-service/web/style.css, https://github.com/IBZAI/GMUFind/blob/ai-service/web/script.js, https://github.com/IBZAI/GMUFind/blob/ai-service/web/aiService.js, https://github.com/IBZAI/GMUFind/blob/ai-service/server.js, https://github.com/IBZAI/GMUFind/blob/ai-service/patriotAI.js

Diagrams: https://github.com/IBZAI/GMUFind/tree/ai-service/docs/deliverable-05-diagrams/ajay

## Software Reuse

Keyword search reused the existing ItemService.getItems() method to load reports and renderItemCard() to display cards that displayed matching item type or description. Reusing these functions from previous deliverables let the search feature use the same data and card layout as the Browse Items page.

Original author of ItemService.getItems() and renderItemCard(): Rikin Shajeev

## Agreement Minutes with the GTA

At the November 20 meeting, the GTA found no issues with our project thus no changes were needed for everything made prior to this sprint. We then proposed to the GTA that the next feature we decided to work on for Deliverable 5 was the Search and Filter feature (GitHub issue #2). She agreed with our chosen feature.

## Takeaways from UX Design, Software Design, and Implementation

### Three examples of UX design refining our product

<img width="350" alt="image" src="https://github.com/user-attachments/assets/2f760246-931a-4d50-bdb8-6d9072e565c5" />

1. **Keyword search above the listings:** Students can search by item type or description before scrolling through the cards/reported items. The placeholder text (not shown in the screenshot) when nothing has been typed yet into the search bar tells the user to search by type or description. The results also update as the user types for better flow. 

***
<img width="500" alt="image" src="https://github.com/user-attachments/assets/5a2204d4-e985-4af1-8211-dfeb057a3002" />

2. **Consistent cards with photos and labeled details:** Every card displays the photo, description, date, and locations in the same spot and order. This makes it easier to compare similar posts (all pairs of keys, for example).

***
<img width="500" alt="image" src="https://github.com/user-attachments/assets/48412ad0-a920-4d69-ae95-e7d5c687625e" />

3. **Dedicated photo upload area:** The report form places a clearly labeled photo upload area at the top of the form. This makes it easy for the finder to attach a picture, giving students browsing the reported items another way to recognize their item.

### Two examples of problems during design 
<img width="600" alt="New Project (12)" src="https://github.com/user-attachments/assets/1b09ecc1-908f-4aa3-a931-ac5591ac3986" /><img width="347" height="263" alt="image" src="https://github.com/user-attachments/assets/ab1c145c-e130-4582-86f2-5a9cfa15f822" />

1. When we first drafted what the Browse Items page would look like (left screenshot), we didn't realize how much the placement of the search bar mattered when it came to keeping the UI intuitive and appealing (so we left it out of the consolidated storyboard UI mock-up to cross that bridge later). After many attempts we decided to put it directly above the listed cards as it is the easiest spot for the student to find the search bar. It also allows for the student to see the listing of cards updating as they're typing.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/90d43eed-c1e9-434a-a2b5-111dc81737d8" /> <img width="600" alt="image" src="https://github.com/user-attachments/assets/626161a3-8fad-4c60-9d95-0acae6c9909c" />

2. Showing the options for the filters by default would add extra controls for students who only want to make a quick search. In response in the design phase, we decided that the filter options should be displayed only when a filter button is clicked (second screenshot) (Progressive Disclosure). 

**IMPORTANT:** Our two UX categories for this deliverable are Search and Progressive Disclosure.

## What's Next for GMUFind

Our next step is to let students submit ownership claims for reported items. The finder would be able to review a claim and decide to accept or reject it. If accepted, the finder and potential owner can coordinate pickup instructions. One the item is picked up, the item report can be marked as returned.