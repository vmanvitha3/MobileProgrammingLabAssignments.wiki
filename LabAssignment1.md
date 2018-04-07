### Mobile/Cloud Programming Lab1 Report
### Souce Code:
<a href="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/tree/master/Lab1/Source/LAB1/LAB1/Login">Click Here</a>


***

<b>Objective:</b>

To create an android application, which does the following:

        * SignIn
        * SignUp


<b>Features:</b>

Application contains many features

* When user clicks on SignIn button, user can

    1. Manually Login to application
    2. Can reset password using “Forgot Password” button
    3. Can login using Facebook

* Once user login successfully, he has homepage which contains menu button using which he can choose either to go to homepage, settings, help or logout of application

* When user clicks on SignUp button, he can register and login to homepage.

<b>Steps:</b>

1. Add Internet permission in the AndroidManifest.xml file.

        <uses-permission android:name="android.permission.INTERNET" />

2. MainActivity.java has two buttons. 

        * SignIn button
        * SignUp button


<b>Input/output Screenshots:</b>

 
<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/MainActivity.PNG">


<b>SignUp:</b>

* When user clicks on SignUp button, it redirects to RegisterAccountActivity.java page which lets user register by entering name, email, username and password.

<b>Input/output Screenshots:</b>

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/RegisterAccWithDetails.PNG">


<b>SignIn:</b>

    * When user clicks on SignIn button, he can perform 3 actions.
    * Manual login
    * Social login (FaceBook)
    * Reset Password using Forgot Password button


<b>Manual Login:</b>
    • Create EditText controls in xml file and get references to them using Id’s.

    • When user tries to login,

    • Checks if username/email is null
         1. If password is null
         2. If both are not null

    • If both username and password is not null, it redirects to HomeActivity.java page using Intent.


<b>Input/output Screenshots:</b>

 
<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/ManualLogin.PNG">



<b>Social Login:</b>

       • Add an activity for Facebook using meta-data in AndroidManifest.xml

       • Follow instructions from the link provided in the class. Login to developer facebook website. Create an application which creates a new app ID and also generate a hash key using keytool command. We add appID in the resources/values/strings.xml file 

             <string name="facebook_app_id">177712182950424</string>
	

<b>Input/output Screenshots:</b>


 <img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/AppIDHashKey.PNG">


• Using Facebook widgets in xml layout file we create a login button for facebook
• We initialize using Facebook SDK

	FacebookSdk.sdkInitialize(getApplicationContext());

• We create a callback manager to keep track of login responses.
	callbackManager = CallbackManager.Factory.create();

• Then set read permissions to get user details
   		loginButton.setReadPermissions("email");
• On successful login access token is created in encrypted format.

• Data is stored in a graph at fb server so we use GraphRequest to access it

• Then we access data from JSON object using user id and store user details in a Bundle and send it to HomeActivity.java using Intent and putExtra()

<b>Input/output Screenshots:</b>

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/FBSuccessfulLogin.PNG">


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/HomePage.PNG">


<b>Forgot Password Feature:</b>

    • It redirects to PasswordRecovery.java activity using Intent to reset and update password

            Intent createNewPassword = new Intent(LoginPageActivity.this, PasswordRecovery.class);
            startActivity(createNewPassword);

<b>Input/output Screenshots:</b>

 
<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/ForgotPasswordFeature.PNG">


<b>Home Page:</b>

• It prints details of user like first and last name, profile picture and email id which is received from previous activity.
• It has a hamburger icon which is created using navigation drawer layout.
• We have added “open” and “close” resources to strings.xml to perform toggle operations 
        <string name="open">Open</string>
        <string name="close">Close</string>
• We create a navigationView widget in xml file
• Under res/menu we create a file which contains items to be displayed in navigation menu(when clicked on hamburger icon) 
        <menu xmlns:android="http://schemas.android.com/apk/res/android">
             <item android:id="@+id/home"
                 android:title="Home">
             </item>

<b>Input/output Screenshots:</b>

 
<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/DrawerLayout.PNG">
 

• We create ActionBarDrawerToggle() instance to perform open and close actions 

        homeToggle = new ActionBarDrawerToggle(this,drawerLayout,R.string.open,R.string.close);

• We also use listener to perform actions

        drawerLayout.addDrawerListener(homeToggle);

• We check if the id of item matches with respective button then we perform action by redirecting the current activity to user requested activity

        
<b>Help Page:</b>

    • Used webview to display support page URL
 

<b>Input/output Screenshots:</b>
 

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/Help.PNG">


<b>Settings Page:</b>

    • Used SwitchCompat widget in the xml file
    • Initially we set all switches to false (their states). We use listener to check for events on switches. Whenever there’s an event on switch we change their value and apply changes.


<img src="settingscode.img">


<b>Input/output Screenshots:</b>
 

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/Settings.PNG">


__Logout Page:

* It gives two options to user.

__Logout

* Cancel
    • To successfully logout we use Intent to redirect from current activity to MainActivity.java

        Intent redirectHome = new Intent(LogOutActivity.this, MainActivity.class);
        startActivity(redirectHome);

    • To cancel logout we again use Intent to redirect from current activity to HomeActivity.java

        Intent redirectLogOut=new Intent(LogOutActivity.this, HomeActivity.class);
        startActivity(redirectLogOut);

<b>Input/output Screenshots:</b>


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab1/Documentation/LogOutPage.PNG">
 

<b>Configurations:</b>


* Android studio with jdk need to be installed in pc

* Create a new app by logging into https://developers.facebook.com/docs/facebook-login/android and generate a hash key using keytool

* Follow steps from the above URL to create a social login page within the application

* Add Internet permissions to the manifest file


<b>Limitations:</b>


* It doesn’t check for email address format when user types email address which can be implemented (but not mentioned in requirements) 
* When user press back button to go back to homepage it cannot print image, email, first and last name of user. All details are lost if user moves to different activity and tries to come back to homepage. And sometimes Facebook profile pic is not loading.


<b>References:</b>


* https://developers.facebook.com/docs/facebook-login/android
* https://www.studytutorial.in/android-facebook-integration-and-login-tutorial
* https://www.numetriclabz.com/android-facebook-integration-and-login/
* http://blog.teamtreehouse.com/add-navigation-drawer-android
* https://www.youtube.com/watch?v=0-7YvU9fz8k&t=410s