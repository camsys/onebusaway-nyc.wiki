## Overview

This document describes the interfaces used by admin users for administrative purposes. It also outlines the steps required to perform various actions such as bundle building, user management, vehicle status etc with screen shots.

Admin web application is only accessible to a few users. There are two types of admin users 
* 'Admin' - This user has has all the privileges and access to all admin utilities
* 'Operator' - This user has limited privileges and access to few admin utilities

Valid credentials are required to use admin interface. Once a user logs in, the welcome page is displayed as shown in the image below

![Admin Welcome page](images/screenshots/admin/welcome.png)

Welcome page has links to several admin utilities. Each utility is described in the following sections with the steps to use it.

### User Management
User management allows an admin user to manage users in the system. An admin user can create, edit or deactivate other users in the system. This tool is only available to 'Admin' user. Once an admin user clicks 'User Management' link on the main page, he/she is navigated to user management interface which looks like this 

![User Management page](images/screenshots/admin/user-management.png)

All the operations provided by this utility are described below

#### Create User

This operation creates a new user in the system. It also assigns the given credentials to this user. A user can be created by clicking on create user link on user management page. The interface for creating a user looks like this

![Create user page](images/screenshots/admin/create-user.png)

Enter user name, password in the respective text boxes. If the user is admin check 'Is Admin' check box and click 'Submit' button. A user can be created either as 'Admin' or 'Operator' but not both. If the operation succeeds, the success message appears at the bottom. **Back to User Management** link can be used to navigate back to user management page if required.

#### Edit User

This operation edits an existing user in the system. This operation can change user password, user role or both. An 'Operator' can be promoted to 'Admin' role using this operation. Edit operation starts with searching an existing user on 'User Management' interface. The search controls auto populates matching results when a user starts typing in the search box. User Details are displayed as soon as user is selected from the suggestions. The user details look like this

![User Details page](images/screenshots/admin/user-details.png)

Edit operation can be performed by clicking edit image under actions in user details table. Once edit image is clicked, the system displays edit section as follows

![Edit USer page](images/screenshots/admin/edit-user.png) 

User who is being edited is displayed with user name and current role in the edit section. An admin user can now enter new password if password is being edited or pick a new role from the 'Roles' drop down. Once all the required changes have been made, the admin user can click 'Submit' button. A success message is displayed at the bottom if edit operation succeeds. 
 
#### Deactivate User

This operation deactivates a user in the system. The deactivated user still stays in the system but his credentials are removed. The deactivated user cannot access the admin web application. 

Deactivate operation follows the same process as edit operation. It begins by searching the required user and displaying his details. Once user details are displayed, an admin user can then click on 'Deactivate' image under actions in 'User Details' table. A confirmation dialog is shown once deactivate is clicked like this

![Delete User page](images/screenshots/admin/delete-user.png)  

A user is deactivated if an admin user clicks 'Ok' button in the confirmation dialog. This operation can also be cancelled by clicking 'Cancel' link in the dialog. A success message is displayed at the bottom if deactivate operation succeeds.
  
### Bundle Building

### Vehicle Status tracking

### Configuration Parameters Utility

### QR Code generation

### API key creation

An admin user can create an API key in the system using this utility. API keys are used by several web service calls to render information on the public facing interfaces. An admin user can access this utility by clicking **Create API Key** link on the welcome page. The interface looks like this

![API Key page](images/screenshots/admin/api-key.png)

Admin user can enter the required API key value in the text box and click create button. A success message is displayed if API key creation succeeds.
  
 