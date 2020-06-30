# [如何引用](https://github.com/ZuoHailong/LoginServiceP/wiki/%E5%A6%82%E4%BD%95%E5%BC%95%E7%94%A8)
### 添加Gradle依赖
[![latest.release](https://jitpack.io/v/ZuoHailong/LoginServiceP.svg)](https://jitpack.io/#ZuoHailong/LoginServiceP)

1.先在项目根目录的 build.gradle 的 repositories 添加:

```
allprojects {
     repositories {
        ...
        maven { url "https://jitpack.io" }
    }
}
```

2.然后在dependencies添加:

```
dependencies {
  ...
  // 中台接口规则Version1.0
  implementation 'com.github.ZuoHailong:LoginServiceP:0.4.2'
  // 中台接口规则Version2.0
  implementation 'com.github.ZuoHailong:LoginServiceP:0.4.8'
}
```

### 初始化设置
在 Application onCreate() 初始化设置
```
LoginService.setConfig(ServiceConfig.newBuilder()
                        .setAppId(String appId)
                        .setBaseUrl(String baseUrl)
                        .setTokenInterceptor(TokenInterceptor tokenInterceptor)
                        .build());
```
* appId：应用标识，公司各应用有各自的appId
* baseUrl：要访问的中台服务器的baseUrl，形如："http://192.168.20.233:30060/" （测试时用此url）
* tokenInterceptor：Token拦截器，用于处理token失效问题

# [独立App](https://github.com/ZuoHailong/LoginServiceP/wiki/%E7%8B%AC%E7%AB%8BApp)
### 查询初始化配置数据
```
/**
  * 查询初始化配置数据
  *
  * @return ServiceConfig 初始化配置的实体类对象
  */
LoginService.getConfig()
```
### 查询租户
```
/**
  * 查询账户所在的租户集合
  *
  * @param account  手机号/账号/邮箱号/身份证号
  * @param callback
  */
LoginService.getTenantList(String account, 
                           LoginService.Callback<List<TenantBean.ResultBean>> callback)
```
注意：此 Api 的 onFailure() 回调不需要处理，因为不会走此回调，所有异常都会在 onSuccess() 以返回 null 的方式体现。
### 设置租户
```
LoginService.setTenantId(String tenantId)
```
### 查询已设置的租户
```
LoginService.getTenantId()
```
### App登录
```
LoginService.login(String account, String password, 
                   LoginService.Callback<LoginBean> callback)
```
### Web登录（扫描二维码）
```
/**
  * 扫描二维码登录，用于Web页管理系统
  *
  * @param activity
  * @param userId   从二维码中扫出的userId
  * @param callback
  */
LoginService.loginQrcode(Activity activity, String centralizerToken, String userId, 
                         LoginService.Callback callback)
```
### 检查密码是否过期
```
LoginService.checkPasswordExpire(String centralizerToken, 
                                 LoginService.Callback<Boolean> callback)
```
### 查询用户信息
```
LoginService.getUserInfo(String centralizerToken, 
                         LoginService.Callback<UserInfoBean.ResultBean> callback)
```
### 修改密码
```
LoginService.modifyPassword(String centralizerToken, String oldPwd, String newPwd, 
                            LoginService.Callback<Boolean> callback)
```
### 获取短信验证码
```
LoginService.getSmsCode(String mobile, String privateKey
                            LoginService.Callback<Boolean> callback)
```
### 验证短信验证码
```
LoginService.checkSmsCode(String mobile, String smsCode, String privateKey
                            LoginService.Callback<Boolean> callback)
```
### 忘记密码
```
LoginService.forgotPassword(String mobile, String smsCode, String newPassword, 
                                      String privateKey, Callback<Boolean> callback)
```

# [GhostApp](https://github.com/ZuoHailong/LoginServiceP/wiki/GhostApp)
### 获取中台token
```
/**
  * 获取中台Token
  * 供GhostApp使用
  * 独立App调用此方法无法获取到中台Token
  *
  * @param context Context
  * @return String 中台Token
  */
LoginService.getCentralizerToken(@Nullable Context context)
```
