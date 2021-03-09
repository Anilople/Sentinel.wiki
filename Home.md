# 简介

根据官方wiki [在生产环境中使用 Sentinel](https://github.com/alibaba/Sentinel/wiki/%E5%9C%A8%E7%94%9F%E4%BA%A7%E7%8E%AF%E5%A2%83%E4%B8%AD%E4%BD%BF%E7%94%A8-Sentinel)

这个仓库定制了Push模式

规则会持久化到[Apollo](https://ctripcorp.github.io/apollo/#/)

每个接入的应用，会发送心跳到dashboard，但是不会从dashboard上读配置，只会从Apollo上读取自己的配置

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

需要为dashboard在Apollo上创建一个项目

![apollo create app](https://user-images.githubusercontent.com/15523186/110469343-7d830680-8114-11eb-9e1c-ed3b187823a8.png)

这里的例子是，

部门：PT
AppId：sentinel

其它的信息不重要

这个项目会给sentinel的dashboard，以及其它需要使用sentinel的应用进行使用


