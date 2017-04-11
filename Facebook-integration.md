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
              .clientId(clientId)
              .redirectUri(redirectUri)
              .permissions(FacebookPermissions.EMAIL, FacebookPermissions.PUBLIC_PROFILE)
              .apiVersion(FacebookApi.DEFAULT_API_VERSION)
              .build();
      ```
   3. Initiate the authorization flow on login button click using the `IdentityProvider` object created:
   `identityProvider.initiateAuthorizationFlow(this);`  
The authorization dialog will be opened in Chrome Custom Tab.
   4. Once the user confirms the requested permissions, the control will be returned to your application with authorization results. The way the control will be returned depends on the way you have initiated the authorization flow. In general Idgie supports two ways to initiate the authorization flow. They differ in where the authorization dialog will be opened and how the control will be returned to your application. When using the first method, the authorization dialog is opened in Chrome Custom Tab and the control is returned via `onNewIntent(Intent intent)` callback method of the activity. This method can only be used if the redirect uri has a custom scheme. In case of Facebook we can use this method. When using this method you need to add some configuration to the activity in the Android Manifest file. You must configure one of your activities so that it can handle certain uris. It might look something like this:
      ```xml
      <activity
          android:name="com.imogene.idgie.sample.MainActivity"
          android:launchMode="singleTask">
              <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                  <action android:name="android.intent.action.VIEW"/>
                  <category android:name="android.intent.category.DEFAULT" />
                  <category android:name="android.intent.category.BROWSABLE" />
                  <data android:scheme="@string/facebook_protocol_scheme"/>
              </intent-filter>
      </activity>
      ```
      There are some required rows in this configuration:
      * `android:launchMode="singleTask"` - ensures that the activity will receive `onNewIntent(Intent intent)` method call with an intent containing authorization results.
      * `<action android:name="android.intent.action.VIEW"/>`
      * `<category android:name="android.intent.category.DEFAULT"/>`
      * `<category android:name="android.intent.category.BROWSABLE"/>`
      * `<data android:scheme="@string/facebook_protocol_scheme"/>` - ensures that the activity will respond to the proper redirect uri. The string resource `@string/facebook_protocol_scheme` contains something like this: fb8756348756487563.  

      When using the second method, the authorization dialog is opened in a `WebView` and the control is returned via `onActivityResult(int requestCide, int resultCode, Intent data)` callback method of the activity or the fragment that have initiated the authorization flow. This method does not have any limitations but you must add the following line to your Android Manifest file:  
      ```xml
      <activity android:name="com.appcraft.idgie.WebActivity"/>
      ```
   5. Retrieve authorization result. Authorization result is referenced to as a `AuthorizationResult` object in the library. You need to extract it from new intent:
      ```java
      @Override
      protected void onNewIntent(Intent intent) {
          super.onNewIntent(intent);
          AuthorizationResult result = identityProvider.extractAuthorizationResultFromIntent(intent);
          if(result != null && result.isAuthorized()){
              AccessToken accessToken = result.getAccessToken();
          }
      }
      ```
   6. Use `FacebookApiManager` class to perform requests to Facebook API:
      ```java
      FacebookApiManager apiManager = new FacebookApiManager.Builder(accessToken).build();
      String[] fields = new String[]{FacebookProfileFields.NAME, FacebookProfileFields.EMAIL};
      FacebookProfile profile = apiManager.getProfile(fields);
      ```
      `getProfile(String... fields)` method must be called on the worker thread.