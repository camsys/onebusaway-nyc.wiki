## Overview

This document describes the interfaces used by admin users for administrative purposes. It also outlines the steps required to perform various actions such as bundle building, user management, vehicle status etc with screen shots.

Admin web application is only accessible to a few users. There are two types of admin users 
* 'Admin' - This user has has all the privileges and access to all admin utilities
* 'Operator' - This user has limited privileges and access to few admin utilities

Valid credentials are required to use admin interface. Once a user logs in, the welcome page is displayed as shown in the image below

![Admin Welcome page](images/screenshots/admin/welcome.png)

Welcome page has links to several admin utilities. Each utility is described in the following sections with the steps to use it.

### User Management
User management allows an admin user to manage users in the system. An admin user can create, edit or delete other users in the system. This tool is only available to 'Admin' user. Once an admin user clicks 'User Management' link on the main page, he/she is navigated to user management interface which looks like this 

![User Management page](images/screenshots/admin/user-management.png)

All the operations provided by this utility are described below

### Create User

This operation creates a new user in the system. It also assigns the given credentials to this user. A user can be created by clicking on create user link on user management page. The interface for creating a user looks like this

![Create user page](images/screenshots/admin/create-user.png)

Enter user name, password in the respective text boxes. If the user is admin check 'Is Admin' check box and click 'Submit' button. A user can be created either as 'Admin' or 'Operator' but not both. If the operation succeeds, the success message appears at the bottom. **Back to User Management** link can be used to navigate to user management page to continue using the user management utility.

### Edit User

### Delete User
  
### Bundle Building

### Vehicle Status tracking

### Configuration Parameters Utility

### QR Code generation