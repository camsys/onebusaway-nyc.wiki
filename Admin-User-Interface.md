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

This tool allows admin user to build and deploy transit bundle to Transit Data Manager (TDM). The deployed bundle is then used by Inference Engine to provide vehicle inference data. This utility can be accessed by clicking **Transit Data Bundle Utility** link on the welcome page. Building and deploying a bundle is a five step process. These steps are shown below

#### Create/Select Bundle Directory

This step is required to upload files on Amazon S3. This directory acts as a source of required bundle files in further steps of bundle building process. The user can either create or select an existing directory. The interface for creating directory looks like this 

![Create Directory page](images/screenshots/admin/bundle-create-directory.png)

The directory name to be created can be entered in the text box. A directory is created on Amazon S3 in the configured S3 bucket after clicking 'Create' button. 

A user can select an existing directory on S3 as well. The interface for selecting an existing directory looks like this

![Select Directory page](images/screenshots/admin/bundle-select-directory.png)

User can choose 'Select Directory' radio button to select an existing directory. Once this option is chosen, the UI displays a list of existing directories from S3 bucket. User can choose the required  directory and click 'Select' button. This directory now becomes a source of bundle files for next steps. User can then press 'Continue' button to proceed.

#### Upload Files

This is a manual step where user has to upload bundle files to the created/selected directory in S3. Following image shows the UI for this

![Upload Files page](images/screenshots/admin/bundle-upload-files.png)

As the screen shot shows, the tool displays exact location for uploading GTFS and STIF files on S3. Once files are uploaded on S3, user can then press 'Continue' button to proceed.

#### Pre Validate Inputs

This step runs validation process on the files uploaded on S3. This interface for validating bundle looks like this 

![Validate Bundle page](images/screenshots/admin/bundle-validate.png)

The validate process can be started by entering bundle name in the text box and clicking 'Validate' button. The validation progress can be viewed by expanding 'Validation Progress' list. The process displays a list of generated .html files once the validation process finishes successfully.

#### Build Bundle

This step actually builds the bundle once it is validated and uploads it to the required directories in S3. The user interface for building a bundle looks like this

![Build Bundle page](images/screenshots/admin/bundle-build.png)

Bundle name is auto populated from the previous step. Bundle building process begins when start and end dates are entered and 'Build Bundle' button is clicked. Optionally, user can enter an email address on the left. Bundle building process sends an email once bundle is ready to this email address. The UI also displays a 'Result Link' where the build results will be displayed once the process is over. Bundle build progress can be viewed by expanding 'Bundle Build Progress' list. The output files generated can be downloaded using 'Download as Zip' button on the UI.

#### Deploy Bundle

![Deploy Bundle page](images/screenshots/admin/bundle-deploy.png)

This display shows the bundles available to push to TDM. The bundle built using previous steps needs to be copied to the location specified on this page. Once the bundle is copied it can be deployed to TDM by clicking 'Deploy Bundle' button.  

### Vehicle Status Display

This tool displays current status of vehicles transmitting data to Bus Time server. It provides an ability to monitor vehicles in service by displaying a snapshot of most recent data on the UI. This utility can be accessed by clicking on **Vehicle Status Display Utility** link on the welcome page. The user interface looks like this 

![Vehicle Status page](images/screenshots/admin/vehicle-status.png)

As shown in the screen shot, a grid displays vehicle data with useful information such as route, inferred DSC, pullin time, pullout time etc. It displays status of the vehicle in the first column. Status image is displayed based on vehicle's last update time and inferred state. Also inferred DSC and observed DSC columns are highlighted in red if their values differ and the values are not one of standard values not in service such as 6, 12, 13 etc. The grid displays 20 records at a time. More records can be viewed by clicking page controls at the bottom of the grid. The grid also displays total records at the bottom right corner. 

Grid data can be auto refreshed by checking auto refresh check box. The auto refresh duration can be changed by clicking on the hyper link next to auto refresh check box. Clicking on hyper link opens a modal dialog to set refresh interval. Grid data can also be refreshed on demand by clicking 'Refresh' button. The page also displays last update time of the data on left corner.

Several filters are provided on the left pane to filter grid data as required. These filter can either be used individually or with one another to filter grid data as required. All the filters look for exact match and do not return partial matched results. Filters can be used by entering filter values and clicking 'Apply' button. Clicking on 'Reset' button resets filter values only and not the grid data. 'Refresh' button needs to be used to reset grid data as well as filters. Filters panel can be collapsed to get a better view at results on the grid. 

Summary information is displayed in boxes at the bottom of the page. It provides a count of number of buses tracked in past 5 minutes, buses inferred in revenue service and buses in emergency status.

Clicking 'Details' link on any record opens a popup as shown

![Vehicle Status Details page](images/screenshots/admin/vehicle-status-detail.png)

Detail popup shows more data about the given vehicle that grid does not capture. It shows information such as head sign, operator id, trip id etc. It also shows a map with vehicle's current location. The popup can be closed by clicking anywhere outside.  

  

### Configuration Parameters Utility

This tool allows setting up configuration parameters for the system. Several configuration parameters are used throughout the system to make it flexible. These configuration parameters are stored on Transit Data Manager (TDM) and are read by different components of the system. This utility allows modifying configuration parameter values through a straight forward interface. This tool can be accessed by clicking **Configuration Parameters Utility** from the welcome page. The interface looks like this

![Config UI page](images/screenshots/admin/config-parameters.png)

All the parameters are displayed by the components they belong to. The components can be expanded/collapsed by clicking on accordion panels on the page. A user can edit parameters and click 'Save' button. This button saves the modified values on TDM machine. If save operation succeeds, a success message appears next to the buttons in yellow background and fades away in some time. Clicking on 'Reset to Previous' reloads the parameters in the interface. This operation wipes out any unsaved changes on the UI. It resets UI to the last saved point and is not intended to roll back any save operation.

If a user makes changes and tries to navigate away without saving, he is presented with a confirmation box as shown below

![Config UI Confirm page](images/screenshots/admin/config-parameters-1.png)

This warns the user that there are some unsaved changes. User can either choose to go back to the page for saving the changes by clicking on 'Stay On Page' button or can leave the page by clicking 'Leave Page' button.
 


 
### QR Code generation

This tool can be used by an admin user to generate Quick Response (QR) Codes for bus stops. QR codes can either be generated individually or as a batch using this tool. This utility can be accessed by clicking **QR Code Generation** link on the welcome page. The interface for this tool looks like this

![QR Code page](images/screenshots/admin/qrcode.png)

This screen shot shows the interface for generating individual QR codes. Admin user can enter a valid stop id and edge dimensions in the respective text boxes and click 'Generate' button. The generated QR code image is displayed at the bottom of the page if the operation succeeds.

QR codes can also be generated in batch using this tool. The generated QR codes are packaged in a zip file which can be saved in a convenient location. The interface for generating QR codes in batch looks as follows

![QR Code Batch page](images/screenshots/admin/qrcode-batch.png)

A Comma Separated (CSV) file needs to be uploaded to generate QR codes in batch. User can upload this file using 'Browse' button. This opens a file browser dialog which can be used to select the required file. Once a file is selected, user needs to enter edge dimensions for the images. The entered edge dimensions are applied to all the generated QR codes. Once user hits generate button, the system parses the uploaded CSV file and generates QR code image for every stop id specified in the CSV file. User is then prompted with a dialog to save the generated zip file.
 
### API key creation

An admin user can create an API key in the system using this utility. API keys are used by several web service calls to render information on the public facing interfaces. An admin user can access this utility by clicking **Create API Key** link on the welcome page. The interface looks like this

![API Key page](images/screenshots/admin/api-key.png)

Admin user can enter the required API key value in the text box and click 'Create' button. A success message is displayed if API key creation succeeds.

### Update configuration files

This tool can be used to deploy configuration files to Transit Data Manager (TDM). It currently supports deploying depot id maps and destination sign code files to TDM.  This tool can be accessed by clicking **Update Configuration Files** link on the welcome page. The interface looks like following image

![Deploy Configuration Files page](images/screenshots/admin/deploy-configuration.png)

As per the instructions on screen shot, the files that need to be deployed should be copied to Amazon S3 manually. Once the files are ready on S3, user can click 'Refresh' button. This queries S3 to check if it has been updated and displays the results under **Files Available to Push to TDM** list on the page. User can then click 'Update Configuration' button for deployment process to begin. Success message is displayed if the deployment succeeds, error message is displayed otherwise.

  
 