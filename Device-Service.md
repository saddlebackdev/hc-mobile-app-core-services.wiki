DeviceService is used to verify the platform if it’s android or ios. To use this service user need to install `react-native-device-info`.

Dependency
`yarn add react-native-device-info`

**Usage**

`import { DeviceService } from ‘hc-mobile-app-core-services ’;`

`DeviceService.isIos ? ‘do something for ios’ : ‘do something for android’`

`DeviceService.isAndroid ? ‘do something for android’ : ‘do something for ios’`

`DeviceService.deviceId // returns unique id for each device`



