<img width="1000" height="700" alt="123" src="https://github.com/user-attachments/assets/4c1263c0-1e23-407b-9fbc-f0ca2769efc2" />

## Use Case Descriptions
**Mark Item Returned:** The finder updates post as resolved after item is physically returned.

**Provide Pickup Instructions:** The finder provides pickup instructions for the lost item to owner.

**Post Found Item:** The finder submits item photo, description, item type, location found, date found, and holding location.

**Review Ownership Claim:** The finder reviews claim request and approves or rejects the claim.

**Register Account:** A student creates an account using their email address. 

**View Item Details:** A potential owner opens a post to see the item details (description, photo, date, etc.) submitted by the finder.

**Search and Filter Posts:** A potential owner searches reported items and can narrow results by item type, date, and location.

**View Pickup Instructions:** The approved owner can review pickup instructions made by the finder to retrive their item.

**Submit Ownership Claim:** An owner submits a claim with identifying details to a finder for their lost item to retrieve.

**Verify Email Address:** The student receives a verification link through an external email service and confirms the email is theirs.

## "Includes" Relationship Explained
The _Register Account_ use case includes _Verify Email Address_ because students must verify their email address in order to complete the registration of their account.


***


## Revised Use Case Diagram Sprint 1
<img width="1000" height="700" alt="revisedUseCase" src="https://github.com/user-attachments/assets/e3a9ef93-bdb4-4494-9de1-cdee7442044a" />

**Revised Use Case Diagram Explanation:** The revised diagram adds a "Browse Found Items" use case to distinguish between searching/filtering through reported items and viewing the posted items. Sprint 1 implements posting a found item, browsing submitted items, and viewing their details in listing cards side by side under the "Browse Items" tab. Of course, the rest of the use cases would be implemented in future sprints.

**Related Issues:**
- [Issue #1: Report a found item](https://github.com/IBZAI/GMUFind/issues/1)
- [Issue #8: Display Saved Item Information](https://github.com/IBZAI/GMUFind/issues/8)
- [Issue #9: Connect reporting, saving, and displaying posts](https://github.com/IBZAI/GMUFind/issues/9)