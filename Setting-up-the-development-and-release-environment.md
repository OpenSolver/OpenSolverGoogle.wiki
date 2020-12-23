Developing and releasing OpenSolver for Google Sheets takes place in two main environments: Google Scripts and Google Cloud Console. 

# Google Scripts

This is where the actual source code for OpenSolver  is. In this sense it is somewhat similar to being in the VBA development environment in Microsoft Excel.

## Getting Access

You will need to be added as an 'editor' via your gmail address by the owner of the Google Scripts project. 

To add someone, the owner of the OpenSolver project will need to:

- Open Google Scripts and navigate to 'My Projects':
![To get here, enter scripts.google.com/home into the browser while signed into Google as the project owner](http://opensolver.org/opensolverwordpress2/wp-content/uploads/2020/12/Screenshot-2020-12-23-160742.png)
- Click on the right-hand side (the three dots) of the OpenSolver project. On the form that opens click 'Share Sheet + Script':
![After clicking on this, a list of emails for people who currently have access will appear, as well as a bar to enter new emails into](http://opensolver.org/opensolverwordpress2/wp-content/uploads/2020/12/Screenshot-2020-12-23-161339.png)
- Enter the email for the person who would like access and set their access level - 'Viewer' or 'Editor'.

You should now be able to view and edit the source code in Google Scripts as well as the example Sheets. 


# Google Cloud Console

Here, you can view information about the usage of OpenSolver, what errors users are experiencing and which OAuth scopes for various Google APIs have been approved for use.

## Getting Access

Again, the owner of the project needs to add you, the new user/editor, via email address. The owner should:

- Open Google Cloud Console by typing in 'console.cloud.google.com' into the browser while signed into Google as the project owner.
- Select 'OpenSolver' from the drop-down menu at the top left (Click on 'Select a project').
- Click on 'IAM & Admin' on the left-hand sidebar:
![](http://opensolver.org/opensolverwordpress2/wp-content/uploads/2020/12/Screenshot-2020-12-23-165733.png)
- A list of permissions should appear, including names and emails, of the various levels of access added users have.
![](http://opensolver.org/opensolverwordpress2/wp-content/uploads/2020/12/Screenshot-2020-12-23-170008.png)
- Click on the top-left hand button '+ Add' to add users and set their level of access.

Once the owner has done this, you should receive an invite link which should direct you to the OpenSolver project on Google Cloud Console/Google Cloud Platform. 
[Here](https://cloud.google.com/iam/docs/granting-changing-revoking-access#granting-console) is a useful link on how to add and remove users from the project on Google Cloud Platform.

