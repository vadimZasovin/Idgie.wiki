1. You need to register an app on the [Facebook website](https://developers.facebook.com/?ref=pf).
   1. Log in to your Facebook account.
   2. Create new app by choosing the "Add new app" menu item in the right top menu.
   3. Enter some information about you and your app:  
![step 1](https://github.com/vadimZasovin/Idgie/blob/master/docs/facebook_step_1.png)
   4. Click "Create App ID" button. App is created! You can find id of your app in the top left corner of the main window
of the opened page:  
![step 2](https://github.com/vadimZasovin/Idgie/blob/master/docs/facebook_step_2.png)
   5. In the "Settings" tab you need to add an native platform for the app - android in our case:  
![step 3](https://github.com/vadimZasovin/Idgie/blob/master/docs/facebook_step_3.png)
   6. Here you need to fill only "Google Play Package Name" field:  
![step 4](https://github.com/vadimZasovin/Idgie/blob/master/docs/facebook_step_4.png)
   7. Click "Save changes". Now you have an configured Facebook app. Save the **app id**, we will need it later. The app id is referenced to as a client id in the library.
2. Initiate the authorization flow in some place in your app. For example, you can have a login page with "Login via Facebook" button.
   1. Create redirect uri. Redirect uri must have the following format: **fb** + **'your app id'** + **://custom path**. For example: fb632756435345384://authorize. Notice the custom uri scheme - fb632756435345384.
   2. Create `IdentityProvider` object:  
   ```java
   IdentityProvider identityProvider = FacebookIdentityProvider.startBuilding()
           .apiVersion(FacebookApi.DEFAULT_API_VERSION)
           .permissions(FacebookPermissions.EMAIL, FacebookPermissions.PUBLIC_PROFILE)
           .clientId(clientId)
           .redirectUri(redirectUri)
           .build();
   ```
   3. Initiate authorization flow on login button click using the `IdentityProvider` object created:
   ```java
   identityProvider.initiateAuthorizationFlow(this);
   ```
   The authorization dialog will be opened in Chrome Custom Tab.
   4. gf