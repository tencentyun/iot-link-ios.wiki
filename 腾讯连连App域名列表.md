| 域名/API                                                | 所属模块               | 对应文件（iOS/Android）                               |
| ------------------------------------------------------- | ---------------------- | -------------------------------------------------|
| https://iot.cloud.tencent.com/api/studioapp             | 公版/开源版 登录前使用 | [TIoTCoreAppEnvironment](https://github.com/tencentyun/iot-link-ios/blob/master/Source/LinkSDK/QCFoundation/TIoTCoreAppEnvironment.m) / BaseService.kt |
| https://iot.cloud.tencent.com/api/studioapp/tokenapi    | 公版/开源版 登录后使用 | [TIoTCoreAppEnvironment](https://github.com/tencentyun/iot-link-ios/blob/master/Source/LinkSDK/QCFoundation/TIoTCoreAppEnvironment.m) / BaseService.kt |
| https://iot.cloud.tencent.com/api/exploreropen/appapi   | OEM版 登录前使用      | [TIoTCoreAppEnvironment](https://github.com/tencentyun/iot-link-ios/blob/master/Source/LinkSDK/QCFoundation/TIoTCoreAppEnvironment.m) / HttpRequest.kt |
| https://iot.cloud.tencent.com/api/exploreropen/tokenapi | OEM版 登录后使用      | [TIoTCoreAppEnvironment](https://github.com/tencentyun/iot-link-ios/blob/master/Source/LinkSDK/QCFoundation/TIoTCoreAppEnvironment.m) / HttpRequest.kt |
| wss://iot.cloud.tencent.com/ws/explorer                 | 长连接 获取到 WS 服务端实时推送设备上下线状态及属性数据 | [TIoTCoreAppEnvironment](https://github.com/tencentyun/iot-link-ios/blob/master/Source/LinkSDK/QCFoundation/TIoTCoreAppEnvironment.m)   / WSClientManager.kt |
| https://iot.cloud.tencent.com/explorer-h5               | H5接入              |                             |  |
| api.heweather.net                                       | 首页天气             | TIoTAppUtil   / WeatherUtils.kt |
| imgcache.qq.com                                         | zzconfig帐号选区域    | TIoTAPPConfig  / CommonField.kt |
| testflight.apple.com/itunes.apple.com                   | AppStore            | TIoTNewVersionTipView.m |  |