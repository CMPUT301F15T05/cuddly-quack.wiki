#### User Story 1: 
##### Use Case 1:  
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |  |
| **Input** | |
| **Flow** |  |
| **Exceptions** | | 
| **Output** |  |
| **Related Artifacts** |  |
##### Test Cases
#Inventory

#### US01.01.01: As an owner, I want to remove, edit, or add an item to my inventory that I want to share. It will have a name, quantity, quality, category, if I want to share it with others, and comments.
##### Use Case 1:  Manage Inventory
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Properly manage items owned, that are chosen to be kept in inventory  |
| **Trigger** | Owner decides to manage items contained in their inventory |
| **PreCondition** | Owner knows name, quantity, quality, category, shareable status, and comments for an item |
| **PostCondition**| On remove, item is deleted. On edit, item status is changed. On add, item is contained in inventory. |
| **Flow** | 1a.

1b.

1c.

 |
| **Exceptions** | If there are no items in inventory | 
| **Includes**| Browse Inventory |
| **Extends** | |
| **Related Artifacts** | //Link to storyboard |
##### Test Cases


#### : US01.02.01: As an owner, I want to view my inventory and its details. 
##### Use Case 2:  Browse Inventory
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | View a list of inventory |
| **Trigger** | |
| **PreCondition** | Owner needs to have items in their inventory |
| **PostCondition**| On success, inventory displayed for user to see details of their belongings |
| **Flow** | 1. User Opens app <br> 2. User requests information from system <br> 3. System requests information from external database <br> 4. System displays inventory contents|
| **Exceptions** | 4.1 If user has an empty inventory, nothing is displayed | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases


####:US01.03.01: As an owner, I want to view each of my inventory items.
##### Use Case 3:  See Item
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Owner is able to see the detailed attributes of an item in their inventory |
| **Trigger** | Owner selects to see details of an item in their inventory  |
| **PreCondition** | Owner holds an item in their inventory and is aware of which item they would like to view |
| **PostCondition**| System displays attributes of item. |
| **Flow** | 1. Owner selects item from inventory <br> 2. System gets information from database <br> 3. System displays information about the item | 
| **Exceptions** | 3.1 Database fails to fetch item, item is not displayed | 
| **Includes**| |
| **Extends** | Browse Inventory |
| **Related Artifacts** |  |
##### Test Cases


#### US01.03.01: As an owner, not every item in my inventory will be shared or listed. Items that are not to publicly shared will not be. As an owner, I might use them for trades.
##### Use Case 4:  Item Sharing
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases


#### US01.04.01: As an owner, I want to edit and modify inventory items.
##### Use Case 5: Modify Items  
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US01.05.01: As an owner, I want to delete inventory items.
##### Use Case 6:  
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US01.06.01 As an owner, I want the category for an item to be one of 10 relevant categories for <Thing>.
##### Use Case 7:  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Owner able to choose relevant category on their item |
| **Trigger** | User attempts to add new item to inventory, and is asked by system to provide category |
| **PreCondition** | Know enough about the item to choose appropriate category  |
| **PostCondition**| System displays categories of item, and adds item to category in database |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | Add |
| **Related Artifacts** |  |
##### Test Cases

#### US01.07.01: As an owner, I want the entry of an item to have minimal required navigation in the user interface. It must be easy to describe an item.
##### Use Case 8:  
|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | User completes desired action with minimal action |
| **Trigger** | User desires to utilize the app to trade items |
| **PreCondition** | User is aware of the app and has knowledge of what they want to accomplish |
| **PostCondition**|  |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#Friends

#### US02.01.01: As an owner, I want to track people I know. Adding a textual username should be enough.

##### Use Case 9: Find User  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Owner will have a user name, and can find others profile |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US02.02.01: As an owner, I want to add friends
##### Use Case 10:  Add Friend
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner, Friend |
| **Goal** | Add friends to friend list |
| **Trigger** | Owner wants to have people to trade with |
| **PreCondition** | Owner has to have knowledge of username  |
| **PostCondition**| Owner creates a friend request |
| **Flow** |  |
| **Exceptions** | If there is a pre-existing request from said friend, the Owner and other User become mutually friends | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US02.03.01: As an owner, I want to remove friends
##### Use Case 11: Remove Friend  
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Remove friends from friend list |
| **Trigger** | Owner no longer wants to trade with friend, or friend is inactive |
| **PreCondition** | Owner has at least a friend |
| **PostCondition**| Owner is is no longer friends with the user |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US02.04.01: As an owner or borrower, I will have a profile where by my contact information and city are recorded.
##### Use Case 12: User Profile 
|  Category | Description |   
|---|---|  
| **Participating Actors** | Owner |
| **Goal** | Owner has a location to keep contact location |
| **Trigger** | Owner wants a location to store their contact info and city |
| **PreCondition** | Owner has an account (account and profile are a one to one relationship |
| **PostCondition**|  |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases

#### US02.05.01: As an owner or borrower, I will be able to view the profile of anyone I know of including friends.
##### Use Case 13: View Profiles  
|  Category | Description |   
|---|---|  
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** | |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |  |
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases


#### US03.01.01: As an borrower, I want to search the inventories of my friends.
##### Use Case 1:  Search Friends Inventory
|  Category | Description |   
|---|---|  
| **Participating Actors** | Borrower |
| **Goal** | Borrower can write queries on friends’ inventories |
| **Trigger** | Borrower wants to find object in friends’ inventories |
| **PreCondition** | Borrower has one or more friends and an account |
| **PostCondition**| Borrower finds all relevant objects from friends’ inventories, or finds no instances |
| **Flow** |  |
| **Exceptions** | Borrower does not have an account or a friend | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |
##### Test Cases
