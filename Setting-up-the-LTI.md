#Getting started with kiwipie and your LMS
[Starting point on LTI set up with your LMS](http://www.edu-apps.org/tutorials.html)

#BlackBoard
Global LTI Configuration
*  Navigate to System Admin -> Building Blocks -> Basic LTI Tool Providers.
*    Click “Register Provider Domain”.
*    For Provider Domain, enter your domain with the index.php included.
*    Make sure the Provider Domain is “Approved”.
*    Under Default Configuration, check “Set globally”.
*    Enter your Tool Provider Key and Tool Provider Secret (needs to be set in your boot.php).
*   Under Institutional Policies, check all three options for User Fields to Send.
*    Save Changes.
    Note: Depending on your version of Blackboard, you may need to navigate to System Admin -> Course Settings -> Course Tools and ensure that the kiwipie LTI tool is set to “Enabled”.

#Moodle
[Please review this page for information.](https://docs.moodle.org/30/en/External_tool). 

*    Navigate to your System Administration panel -> Plugins -> Activity Modules -> External Tools -or- LTI (depending on your version of Moodle).
*    Click “Add external tool configuration”.
*    Name the configuration (for example: “Kiwipie”).
*    Enter your Tool Base URL (Remember that you must include the index.php in the URL)
*    Enter your Consumer Key and Shared Secret (as set in your boot.php).
*    Check the box for “Show tool type when creating tool instances”.
*    Select “Always” for all three options under Privacy.
*    Check the box that says “Force SSL” under Privacy.
*    Save changes.

#Canvas
*    Navigate to a course.
*    Click “Settings” in the menu on the left.
*    Click “Apps”.
*    Click “View App Configurations”.
*    Click “Add New App”.
*    Title the configuration.
*    Enter the Consumer Key and Shared Secret (as set in boot.php)
*    For URL, enter the web location of your kiwipie install( with index.php in the url)
*    For Domain, enter: yourdomain.com
*    For Privacy, select “Public”.
*    Click “Submit”.
