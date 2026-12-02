## Change Log
During the final sprint, we expanded the Browse Items page to support keyword search. The page already loaded found item reports from SQLite through Express. Keyword matching was added on the browse page and displays the relevant posts/reports/items.

## Technology Used
We used HTML to structure the "Browse Items" page and report form, CSS for colors, style, and formatting. JavaScript handles item reports, requests to server, and displaying item reports. It also powers keyword search on the Browse Items page by matching the search text against item types and descriptions and updating the visible cards.

Node.js runs the backend, and Express is the server and handles GET and POST requests through /api/items. The server also checks required fields before accepting item reports. SQLite serves as database storage so reports remain available even after restarts.

Of course, GitHub was used to manage changes, work on separate branches, and combine our individual work to create our final product for this deliverable.

## Contributions and Design Decisions

### Idris Barakzai - Keyword Search
Added keyword search to Browse Items. The page matches the search text against each report's item type or description and updates the cards/items displayed (keeps updating as the user is typing). If no reports match, the page displays "No matching items."

Created four diagrams illustrating the interface change (specifically on the Browse Items page), sequence diagram regarding the calls, keyword matching item type or description logic, and the overall architecture. 

Source code: https://github.com/IBZAI/GMUFind/tree/keyword-search

## Software Reuse

Keyword search reused the existing ItemService.getItems() method to load reports and renderItemCard() to display cards that displayed matching item type or description. Reusing these functions from previous deliverables let the search feature use the same data and card layout as the Browse Items page.

## Agreement Minutes with the GTA

At the November 20 meeting, the GTA found no issues with our project thus no changes were needed for everything made prior to this sprint. We then proposed to the GTA that the next feature we decided to work on for Deliverable 5 was the Search and Filter feature (GitHub issue #2). She agreed with our chosen feature.

## Takeaways from UX Design, Software Design, and Implementation

<img width="350" alt="image" src="https://github.com/user-attachments/assets/2f760246-931a-4d50-bdb8-6d9072e565c5" />

1. **Keyword search above the listings:** Students can search by item type or description before scrolling through the cards/reported items. The placeholder text (not shown in the screenshot) when nothing has been typed yet into the search bar tells the user to search by type or description. The results also update as the user types for better flow. 

***
<img width="500" alt="image" src="https://github.com/user-attachments/assets/5a2204d4-e985-4af1-8211-dfeb057a3002" />

2. **Consistent cards with photos and labeled details:** Every card displays the photo, description, date, and locations in the same spot and order. This makes it easier to compare similar posts (all pairs of keys, for example).

***
<img width="500" alt="image" src="https://github.com/user-attachments/assets/48412ad0-a920-4d69-ae95-e7d5c687625e" />

3. **Dedicated photo upload area:** The report form places a clearly labeled photo upload area at the top of the form. This makes it easy for the finder to attach a picture, giving students browsing the reported items another way to recognize their item.