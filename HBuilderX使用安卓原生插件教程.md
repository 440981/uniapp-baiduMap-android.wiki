# HBuilderX添加插件并打包
##### 1:在项目下创建nativeplugins文件夹
##### 2:在nativeplugins文件夹下创建插件名文件夹-如:baidu-plus
##### 3:在baidu-plus下创建package.json文件
###### uni原生插件描述文件，完整格式如下：
###### 注意：配置文件为 json 格式，不能有注释，否则会解析失败
```json
{
    "name": "插件名称",
    "id": "插件标识，需要保证唯一性",
    "version": "插件版本号",
    "description": "插件描述信息",
    "_dp_type":"nativeplugin",
    "_dp_nativeplugin":{
        "android": {
            "plugins": [
                {
                    "type": "module|component, 必填, 根据插件类型选择",
                    "name": "必填, 注册插件的名称, 注意：module 的 name 必须以插件id为前缀或和插件id相同，比如 `DCTestUniPlugin-TestModule`，其中 DCTestUniPlugin 为插件的id，避免与其他插件冲突，component 的 name 没有强制要求，但是也要保证唯一比如 `dc-map`",
                    "class": "必填, 注册插件的类名"
                }
            ],
            "hooksClass": "可选, 事件钩子注册类名",
            "integrateType": "必填, 可取值aar|jar",
            "dependencies": [
                "可选, 依赖的库名称"
            ],
      "excludeDependencies": [
        "可选，需要排除的HX内置模块依赖库名称"  //HBuilderX3.1.18+支持：仅在插件与HX内置模块依赖库存在冲突时可能需要，使用前请联系管理员确认
      ],
            "compileOptions": {  //可选，Java编译参数配置
                "sourceCompatibility": "1.8",
                "targetCompatibility": "1.8"
            },
            "abis": [
                "可选, 支持的abi类型, 可取值armeabi-v7a|arm64-v8a|x86"
            ],
            "minSdkVersion": "可选，支持的Android最低版本，如21",
            "useAndroidX": false,   //可选，是否兼容使用AndroidX  3.2.5+版本后废弃该属性
            "permissions": [
                "可选, 要使用的Android权限列表"
            ],
            "parameters": {
                "插件需要配置的参数名称, 如appid": {
                    "des": "参数描述",
                    "key": "AndroidManifest.xml中添加meta-data节点！对应android:name属性值, 如GETUI_APPID",
                    "placeholder": "build.gradle中添加到manifestPlaceholders中的字段名"
                }
            }
        },
        "ios": {
            "plugins": [
                {
                    "type": "必填, module|component, 根据插件类型选择",
                    "name": "必填, 注册插件的名称, 通常与插件标识一致",
                    "class": "必填, 注册插件的类名" 
                }
            ],
            "integrateType": "必填, 可取值framework|library",
            "hooksClass": "可选, 事件钩子注册类名",
            "frameworks": [
                "依赖的系统库(系统库有.framework和.tbd和.dylib类型)，和第三方.framework动态库;（.a 库或 .framework**静态库**直接放到ios根目录即可，不需要配置）"
            ],
            "embedFrameworks": [
                "依赖的.framework动态库（注意.framework动态库也需要在上面的 frameworks 节点添加配置，同样将动态库.framework文件放到 ios 目录）"
            ],
            "capabilities": {    // 配置应用的capabilities数据（根据XCode规范分别配置到entitlements和plist文件中）
                "entitlements": {    // 合并到工程entitlements文件的数据（json格式）
                },
                "plists": {    // 合并到工程Info.plist文件的数据（json格式）
                }
            },
            "plists": {    // 自定义配置工程Info.plist文件的数据（json格式），优先级高于capabilities->plists
            },
            "assets": [    //HBuilderX2.3.4及以上版本支持
                 "可选，插件要使用的xcassets文件列表，相对于ios目录的路径"
            ],
            "privacies": [
                "可选, 插件使用到的隐私列表，如NSPhotoLibraryUsageDescription"
            ],
            "embedSwift": false,   // 开启 swift 编译支持，如果插件使用了 swift 需要配置此项
            "deploymentTarget": "8.0, 可选，支持的iOS最低版本",
            "validArchitectures": [    // 可选，支持的CPU架构类型
                 "arm64"    //支持多个值，可取值：arm64 arm64e armv7 armv7s x86_64
            ],
            "parameters": {
                "插件需要配置的参数名称, 如appid": {
                    "des": "参数描述信息",
                    "key": "参数需要配置到info.plist中的键名, 嵌套时使用:分割，如getui:appid"
                }
            },
            "resources": [
                "可选, 插件要使用的资源文件列表，相对于ios目录的路径 ，HX 3.2.0+ 版本不在推荐使用，请参考文档下面的 “依赖资源文件” 说明"
            ]
        }
    }
}
```
##### 4:在baidu-plus下创建android文件夹
##### 5:把插件aar包放到android文件夹下,如果有jar包需要在android下创建libs文件夹存放
##### 最终格式如下
![](http://192.168.14.163:4999/server/index.php?s=/api/attachment/visitFile/sign/df3113a49fc5d0dc2cbb31d427c8ef5e)
##### 6:点击manifest.json文件添加插件
![](http://192.168.14.163:4999/server/index.php?s=/api/attachment/visitFile/sign/4b2c3d7a066cd6b53e36e49529425d72)
### **重点!重点!重点! 必须使用自定义基座打包原生插件才能生效**
##### 点击HBuilderX上部的运行-手机或模拟器-制作自定义调试基座
##### 没有特殊需求 证书没有特殊要求
![](http://192.168.14.163:4999/server/index.php?s=/api/attachment/visitFile/sign/a7744b22b96670b4e3e8b903b0838cfa)
##### 打包成功后 点击HBuilderX上部的运行-手机或模拟器-运行基座选择 选择自定义调试基座
![](http://192.168.14.163:4999/server/index.php?s=/api/attachment/visitFile/sign/9a30272e920c11cf32a23f466dca9ca8)
##### 然后就可以运行到模拟器或者真机了 **只要nativeplugins文件夹下的文件没有改动都可以直接运行项目,但是如果有改动必须重新进行自定义基座打包,否则不会生效**
