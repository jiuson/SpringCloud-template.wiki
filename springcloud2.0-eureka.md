# 这个是一个以Eureka为注册中心的微服务示例，工程的组织方式是maven多级工程
## springcloud2.0-eureka是root工程，添加所有子工程都需要的公共依赖如下：
* SpringBoot的版本号：2.1.0.RELEASE
* SpringCloud的版本号：Greenwich.M1
* SpringCloud-Alibaba的版本号：0.9.0.RELEASE

## 一级工程列表主要包含微服务主要的功能模块如下：
### 1、springcloud2.0-yipinketang-eureka-server提供Eureka Server微服务注册中心
### 2、springcloud2.0-yipinketang-zuul_gateway提供Zuul网关服务
### 3、springcloud2.0-yipinketang-eureka-client Eureka客户端服务（业务代码存放于此）
### 4、springcloud2.0-yipinketang-provider-service Eureka客户端——服务提供方（业务代码存放于此）
### 5、springcloud2.0-yipinketang-provider_1-service Eureka客户端——服务提供方（业务代码存放于此）
### 6、springcloud2.0-yipinketang-consumer-service Eureka客户端——服务调用方（业务代码存放于此）
### 7、zipkin-monitor 微服务链路跟踪监控服务（暂未调通）
### 8、spring-cloud-stream-rocketmq 消息服务（rocketmq）














