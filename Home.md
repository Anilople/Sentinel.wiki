# 简介

根据官方wiki [在生产环境中使用 Sentinel](https://github.com/alibaba/Sentinel/wiki/%E5%9C%A8%E7%94%9F%E4%BA%A7%E7%8E%AF%E5%A2%83%E4%B8%AD%E4%BD%BF%E7%94%A8-Sentinel)

这个仓库定制了Push模式

规则会持久化到[Apollo](https://ctripcorp.github.io/apollo/#/)

每个接入的应用，会发送心跳到dashboard，但是不会从dashboard上读配置，只会从Apollo上读取自己的配置

# 快速体验

这里使用的是 https://github.com/ctripcorp/apollo 中提供的演示环境

```properties
apollo.meta = http://106.54.227.205:8080
apollo.cluster = default
```

## 启动dashboard

```bash
git clone https://github.com/Anilople/Sentinel.git
cd Sentinel/sentinel-dashboard
mvn clean package -DskipTests
cd target
java -jar sentinel-dashboard*.jar
```

访问http://localhost:8080并登录

![实时监控](https://user-images.githubusercontent.com/15523186/110650364-7122aa80-81f5-11eb-8110-dee7f8f0af58.png)

可以看到dashboard对自己的实时监控

## 启动sentinel-demo-apollo

```bash
git clone https://github.com/Anilople/sentinel-demo-apollo.git
cd sentinel-demo-apollo
mvn clean package -DskipTests
cd target
java -jar sentinel-demo-apollo.jar
```

访问
http://localhost:8081/echo?id=3
多点击几次

然后可以看到dashboard上显示

![sentinel demo apollo](https://user-images.githubusercontent.com/15523186/110650906-eb532f00-81f5-11eb-8bb7-10ee3cf81100.png)

## 配置限流规则

接下来可以对`sentinel.demo.apollo`编辑流控规则、降级规则、热点规则、系统规则、授权规则

相关的信息会持久化到Apollo配置中心里面

查看对`sentinel.demo.apollo`的配置是否生效，可以通过

* WebUI: dashboard
* actuator监控: http://localhost:8081/actuator/sentinel
* sentinel对外暴露的http接口: http://localhost:8720/getRules?type=flow

配置成功后，可以尝试访问被限制的资源

# 快速接入

# 设计

如官方参考图

![](https://user-images.githubusercontent.com/9434884/53381986-a0b73f00-39ad-11e9-90cf-b49158ae4b6f.png)

配置更新流程如下

```mermaid
graph LR
  user --> |通过Web UI操作|dashboard
  dashboard --> |通过Apollo Open Api放置app配置|Apollo
```

app读取Sentinel数据源如下

```mermaid
graph LR
  apollo --> |被读取|app
```

app只负责从Apollo上读取配置，读到什么就使用什么

# 管理

在设计上利用了**公共的Namespace的配置能被任何项目读取**这个特性

由于公共namespace容易重名，并且平时创建公共namespace时也会自动加上部门作为前缀

所以在管理上，以部门为单位，一个部门一套sentinel dashboard

所有这个部门下的应用，会直接使用这套sentinel dashboard

sentinel dashboard在为其它项目创建公共的Namespace时，也会加入部门的名字

# 部署

## 为dashboard在Apollo上创建项目

需要为dashboard在Apollo上创建一个项目

![apollo create app](https://user-images.githubusercontent.com/15523186/110469343-7d830680-8114-11eb-9e1c-ed3b187823a8.png)

这里的例子是，

* 部门：PT
* AppId：sentinel

部门PT只是一个示例，可以根据自己的需求换成其它部门

其它的信息不重要

这个项目会给sentinel的dashboard，以及其它需要使用sentinel的应用进行使用

## 为dashboard在Apollo上创建Namespace

这里只会使用properties格式的Namespace

### application

私有

sentinel官方的dashboard配置，原封不动地放入

```properties
#spring settings
spring.http.encoding.force = true
spring.http.encoding.charset = UTF-8
spring.http.encoding.enabled = true

#cookie name setting
server.servlet.session.cookie.name = sentinel_dashboard_cookie

#logging settings
logging.level.org.springframework.web = INFO
logging.file = ${user.home}/logs/csp/sentinel-dashboard.log
logging.pattern.file = %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
#logging.pattern.console= %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n

#auth settings
auth.filter.exclude-urls = /,/auth/login,/auth/logout,/registry/machine,/version
auth.filter.exclude-url-suffixes = htm,html,js,css,map,ico,ttf,woff,png
# If auth.enabled=false, Sentinel console disable login
auth.enabled = true
auth.username = sentinel
auth.password = sentinel

# Inject the dashboard version. It's required to enable
# filtering in pom.xml for this resource file.
sentinel.dashboard.version = 1.8.1
```

### custom

私有

自定义的dashboard配置

```properties
# 控制台UI左上角显示的内容
sentinel.dashboard.version = 1.8.1Apollo分布式配置中心定制版
# 需要操作Portal上的哪个环境
env = DEV

# portal地址
sentinel.apollo.open.api.portal-url = http://106.54.227.205/
# open api使用的token，需要从管理员处申请token并赋权到项目上
sentinel.apollo.open.api.token = a610c865a7fae479cb40549f8cae540788f7d5f4
# open api使用标记哪个用户操作了配置，推荐使用sentinel dashboard的负责人
sentinel.apollo.open.api.operate-user = sentinel
```

需要修改


### PT.sentinel

公共

dashboard以及每个接入的项目都要使用，前缀为`PT.`是因为部门是`PT`

```properties
spring.cloud.sentinel.transport.dashboard = localhost:8080
sentinel.apollo.public.namespace-prefix = PT.sentinel.

project.name = ${app.id}
spring.cloud.sentinel.enabled = true
spring.cloud.sentinel.eager = true

sentinel.apollo.public.namespace-name = ${sentinel.apollo.public.namespace-prefix}${project.name}

sentinel.apollo.public.suffix.FLOW = .sentinel.FLOW
sentinel.apollo.public.suffix.DEGRADE = .sentinel.DEGRADE
sentinel.apollo.public.suffix.PARAM_FLOW = .sentinel.PARAM_FLOW
sentinel.apollo.public.suffix.SYSTEM = .sentinel.SYSTEM
sentinel.apollo.public.suffix.AUTHORITY = .sentinel.AUTHORITY
sentinel.apollo.public.suffix.GW_FLOW = .sentinel.GW_FLOW
sentinel.apollo.public.suffix.GW_API_GROUP = .sentinel.GW_API_GROUP

spring.cloud.sentinel.datasource.FLOW.apollo.namespace-name = ${sentinel.apollo.public.namespace-name}
spring.cloud.sentinel.datasource.FLOW.apollo.rule-type = FLOW
spring.cloud.sentinel.datasource.FLOW.apollo.flow-rules-key = ${project.name}${sentinel.apollo.public.suffix.FLOW}
spring.cloud.sentinel.datasource.FLOW.apollo.default-flow-rule-value = []

spring.cloud.sentinel.datasource.DEGRADE.apollo.namespace-name = ${sentinel.apollo.public.namespace-name}
spring.cloud.sentinel.datasource.DEGRADE.apollo.rule-type = DEGRADE
spring.cloud.sentinel.datasource.DEGRADE.apollo.flow-rules-key = ${project.name}${sentinel.apollo.public.suffix.DEGRADE}
spring.cloud.sentinel.datasource.DEGRADE.apollo.default-flow-rule-value = []

spring.cloud.sentinel.datasource.PARAM_FLOW.apollo.namespace-name = ${sentinel.apollo.public.namespace-name}
spring.cloud.sentinel.datasource.PARAM_FLOW.apollo.rule-type = PARAM_FLOW
spring.cloud.sentinel.datasource.PARAM_FLOW.apollo.flow-rules-key = ${project.name}${sentinel.apollo.public.suffix.PARAM_FLOW}
spring.cloud.sentinel.datasource.PARAM_FLOW.apollo.default-flow-rule-value = []

spring.cloud.sentinel.datasource.SYSTEM.apollo.namespace-name = ${sentinel.apollo.public.namespace-name}
spring.cloud.sentinel.datasource.SYSTEM.apollo.rule-type = SYSTEM
spring.cloud.sentinel.datasource.SYSTEM.apollo.flow-rules-key = ${project.name}${sentinel.apollo.public.suffix.SYSTEM}
spring.cloud.sentinel.datasource.SYSTEM.apollo.default-flow-rule-value = []

spring.cloud.sentinel.datasource.AUTHORITY.apollo.namespace-name = ${sentinel.apollo.public.namespace-name}
spring.cloud.sentinel.datasource.AUTHORITY.apollo.rule-type = AUTHORITY
spring.cloud.sentinel.datasource.AUTHORITY.apollo.flow-rules-key = ${project.name}${sentinel.apollo.public.suffix.AUTHORITY}
spring.cloud.sentinel.datasource.AUTHORITY.apollo.default-flow-rule-value = []
```

需要修改的地方有
```properties
# dashboard的地址
spring.cloud.sentinel.transport.dashboard = localhost:8080
# 为每个项目创建的公共Namespace都会使用这个前缀
sentinel.apollo.public.namespace-prefix = PT.sentinel.
```
