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