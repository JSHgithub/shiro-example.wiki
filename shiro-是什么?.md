- 简单、轻量的 Java 安全框架

## 身份认证

- Subject：主体，包括 Principals 和 Credentials
- Realm：验证主体的数据源
- Principals：身份，用户名、邮箱等
- Credentials：凭证，密码、数字证书

身份认证流程

- 设置 SecurityManager
- 调用 Subject.login(token) 进行登录
- SecurityManager 委托给 Authenticator 进行身份验证
- Authenticator（默认 ModularRealmAuthenticator）调用 AuthenticationStrategy 进行多 Realm 身份验证
- Authenticator 把相应的 token 传入 Realm 获取身份验证信息

Realm

- IniRealm
- PropertiesRealm
- JdbcRealm

AuthenticationStrategy

- FirstSuccessfulStrategy：返回第一个Realm身份验证成功的认证信息
- AtLeastOneSuccessfulStrategy：返回所有Realm身份验证成功的认证信息
- AllSuccessfulStrategy：返回所有 Realm 身份验证成功的认证信息

## 授权

授权粒度
- 角色：粗粒度
- 资源：细粒度

授权方式
- 编程式

```java
  Assert.isTrue(SecurityUtils.getSubject().hasRole("admin"));
```
- 注解式

```java
  @RequiresRoles("admin") 
```
- JSP 标签

```jsp
  <shiro:hasRole name="admin"></shiro:hasRole> 
```
字符串通配符权限

```java
 WildcardPermission.implies(Permission p) // 可根据业务灵活扩展
```
授权流程
- Subject.isPermitted() 并委托给SecurityManager
- SecurityManager 委托给 Authorizer
- Authorizer 通过 PermissionResolver 把字符串转换成相应的 Permission 实例
- 调用相应的 Realm 获取 Subject 相应的角色/权限用于匹配传入的角色/权限
- Authorizer 委托给 ModularRealmAuthorizer 进行循环判断

## 加密

散列算法
- MD2
- MD5
- SHA1
- SHA256
- SHA384
- SHA512

对称加密
- AES
- Blowfish

加密密码服务
- PasswordService
- DefaultPasswordService 默认实现
- 随机生成盐

验证密码服务
- CredentialsMatcher
- HashedCredentialsMatcher 散列实现
- 需要实现生成密码散列值的算法且和生成密码时的算法一样
- 可以提供自己的盐

## Web 集成

过滤器
- DefaultFilter 默认拦截器，自动注册，可禁用
- DefaultFilterChainManager 维护着 url 模式与拦截器链的关系

|拦截器名|拦截器类|说明|
|---:|---:|---:|
|authc|FormAuthenticationFilter|内置登录实现，基于表单的验证|
|anon|AnonymousFilter|匿名拦截器|
|logout|LogoutFilter|退出拦截器|
|user|UserFilter|用户拦截器|
|perms|PermissionsAuthorizationFilter|权限授权拦截器|
|roles|RolesAuthorizationFilter|角色授权拦截器|
||OncePerRequestFilter|保证一次请求只调用一次|
||AdviceFilter|设计思想类似 SpringMVC|
||PathMatchingFilter|提供了 url 模式过滤的功能|

url 模式匹配顺序

```java
 /bb/**=filter1  
 /bb/aa=filter2  
 /**=filter3 
```
如果请求的url是“/bb/aa”，按照配置中的声明顺序,将使用filter1进行拦截。

## shiro、spring security 对比

| |shiro|spring security|
|---:|---:|---:|
|web|支持|支持|
|非 web|支持|支持|
|spring|可集成、可独立|不能脱离 spring|
|session|支持|支持|
|cache|支持|支持|
|remember me|支持|支持|
|encrypt|支持|支持|
|OAuth|支持|支持|
|SSO|支持|支持|
|学习成本|低|高|
|实例|SpringSide||

## 注意

- 当我们使用了 RequiresRoles 与 RequiresPermissions 注解，也就意味着您把代码写死了，这样如果数据库里的 Role 或 Permission 更改了，代码也就无效了。
- 验证码过滤器需要放到 Shiro 之后，因为 Shiro 将包装 HttpSession，可能造成两次的 sesison id 不一样。
- Shiro 先走自己的 Filter 体系，然后才会委托给 Servlet 容器的 FilterChain 进行 Servlet 容器级别的 Filter 链执行。

## 问题

- 多 Realm 应用场景
- @RequiresRoles、@RequiresPermissions 如何工作

## 说明

以上部分内容摘自[张开涛的博客-跟我学shiro](http://jinnianshilongnian.iteye.com/blog/2018398)，特此说明。