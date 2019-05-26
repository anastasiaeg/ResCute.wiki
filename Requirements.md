## Overall View
This section provides an overview of the ResCute platform's required functionality for shelter owners, adopters, administrators in order to satisfy the needs of all user types and thereby creating a comprehensive system for pet-owner pairing. 

## Formal Requirements

### UC1 Shelter sign up
**Preconditions**:
* The shelter does not exist in the ResCute system.

**Mainflow**:
* The shelter admin can sign up for a shelter account and shelter admin account in one application [S1].

**Subflows**:
* [S1] Shelter admin signs up for an account by entering their shelter information - shelter name, address, shelter permit, email address linked to the shelter, password. Administrators of the system will verify that the shelter and admin are valid. Administrators will add a shelter and user to the database. The shelter admin will receive an email with a link to verify their account. 

### UC2 User Sign up.
**Preconditions**:
* The user does not exist in the ResCute system. 

**Mainflow**:
* The regular user can sign up for an account through the regular sign up page [S1].
* Shelter admin can add a new staff member [S2].

**Subflows**:
* [S1] The regular user can sign up for an account by entering their email and password. The user will receive an email with a link to verify their email. 
* [S2] Shelter admin goes to shelter staff page. Clicks on "Add new staff member". Fills out the information containing email address and password. The user will receive an email with a link to verify their email. 


### UC3 User Authentication.
**Preconditions**:
* The user has been created in the system in UC1 or UC2.

**Mainflow**:
* The user enters their email and password to login to the application. The user is redirected to their role-based homepage upon successful login [S1].

**Subflows**:
* [S1] Regular user will be redirected to the browse page. Shelter admins will be redirected to the homepage of their shelter. Administrator users will be redirected to the shelter management page.

### UC3 Profile. 
**Preconditions**:
* The user has been authenticated in the system in UC3.

**Mainflow**:
* The regular user can view [S1] and edit [S2] their profile, view shelter profile [S3].
* Shelter staff can view [S1] and edit [S2] their own profile, as well as, view [S3] and edit [S4] the profile of the shelter.

**Subflows**:
* [S1] Users can view general information about themselves including name, age, location, preferred pet, etc. 
* [S2] Users can edit their information including general information, email address, and password. 
* [S3] Everyone can view shelter's information: address, hours, description, types of pets in the shelter, etc. 
* [S4] Shelter staff can edit any information of the shelter.

### UC4. Search
### UC5. Administration Management
### UC6. Shelter Management
### UC7. Save shelters and pets
