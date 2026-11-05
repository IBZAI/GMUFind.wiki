## GMUFind: A Virtual Lost and Found

GMUFind is a web application being created for a CS321 project meant to help students find any items they may have lost on campus. It provides a central place to look after losing an item on campus.

# Features

* Create posts of stranded items with descriptions, photos, dates, and locations.
* Search and filter listings to find items easier.
* Potential owners submit a claim for an item post.
* Posters review claim requests and can either approve or deny.
* Mark as returned after lost item is given back to owner.

# Team Members
* Idris Barakzai
* Edison Nguyen
* Rikin Shajeev
* Ajay Sivakumar

# Challenges
The first challenge we faced was researching the proper HTML, CSS, and JavaScript tools needed to take what we had on the storyboard and make a working MVP that resembles it. Creating the report form required lots of trial and error to get the spacing and formatting correct so that the user knows what each input field is asking for. 

Another challenge was connecting both the "Report a Found Item" page and the "Browse Items" page. The submitted item information needed to be stored in session storage (to be replaced with a database for real use) correctly so users could browse reported items. This required coordination with the report form and display box in the browse items page.

# Implementation Summary
**FINAL BUILD/MVP FOR SPRINT 1 IS IN "browse-items" BRANCH**
* **web/index.html:** Defines the "Browse Items" page, it holds the header along with the reported found items. 
* **web/report.html:** Defines the page holding the item report form which has input fields for item type, description, date found, location found, and holding location while also including an input field for image files only (meant for the found item image). 
* **web/script.js:** Collects item information inputted into the form in report.html and stores in sessionStorage then the stored info is displayed on the "Browse Items" page.
* **web/style.css:** Defines colors, fonts, spacing and formatting of the website.