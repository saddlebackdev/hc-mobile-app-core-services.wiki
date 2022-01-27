Storage Service is used for storing data on the local storage of mobile phones. Currently, it supports Async Storage only.

## Dependency 
`yarn add @react-native-async-storage/async-storage`

## Methods
* **setItem** - The `setItem(key: string, value: string, type: string)` method of the Storage interface, when passed a key name and value, will add that key to the given Storage object, or update that key’s value if it already exists. The type is the type of storage user want to use currently its default value is **‘asyncStorage’**

* **getItem** - The `getItem(key: string, type: string)` method of the Storage interface, when passed a key name, will return that key’s value, or null if the key does not exist, in the given Storage object.  The type is the type of storage user want to use currently its default value is **‘asyncStorage’**

* **removeItem** - The `removeItem(key: string, type: string)` method of the Storage interface, when passed a key name, will remove that key from the given Storage object if it exists. The type is the type of storage user want to use currently its default value is **‘asyncStorage’**

## Usage
```
import { StorageService } from ‘./hc-mobile-app-core-services’;

await StorageService.setItem(‘accessToken’, ‘value’, ‘asyncStorage’);
await StorageService.getItem(‘accessToken’, ‘asyncStorage’);
await StorageService.removeItem(‘accessToken’, ‘asyncStorage’);

```

