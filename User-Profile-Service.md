UserProfileService Provides Crud Operation for the user like get, create and update user.

## Methods
* **updateUserProfile** - accepts two-parameter (url:string, user:User). The URL is the API URL to be called and the user is the user data to be updated through the api.
* **getUserProfile** -  accepts one parameter (url:string). The url is the API url to be called. 
* **createUserProfile** - accepts two-parameter (url:string, user:User). The url is the API url to be called and the user is the user data to be updated through the api.
* **getPermissions** - returns all permissions provided to users and accepts one parameter (url:string). The url is the API url to be called.
* **getPersonCredentials** - returns credentials of user like access token, deviceId e.t.c.

## Usage
```
import { UserProfileService } from hc-mobile-app-core-services;

UserProfileService.getUserProfile('someurl', {id:1 , firstName: 'test', lastName: 'test1'} // data to be updated)

UserProfileService.createUserProfile('someurl', {id:1 , firstName: 'test', lastName: 'test1'} // data to be created)

UserProfileService.getPermissions('someurl'} 

UserProfileService.getPersonCredentials('someurl'} 
```