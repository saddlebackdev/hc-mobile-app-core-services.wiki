# Auth Service

Auth Service Provides different methods and functions required for login and logout using an identity server. It uses `react-native-app-auth` as a library dependency.

To used this service user should install `react-native-app-auth` library.

`yarn add react-native-app-auth` 

## Methods
1.  **login**- used for login in the app. Accepts two-parameter (**config**: any, **storageType**: string). Where config is the config for identity server and storageType is a type of storage used to store data like token after login.
2. **isLoggedIn** - used to check if person is logged in or not, returns a boolean
3. **logout** - used for logging out the user. Accepts two-parameter (**config**: any, **storageType**: string).
4. **getAccessToken**- Return Access token of the user, when the user is logged in.

