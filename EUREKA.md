#### `spring cloud` 组件之[`Eureka`简介](http://cloud.spring.io/spring-cloud-static/spring-cloud-netflix/1.3.5.RELEASE/single/spring-cloud-netflix.html#_service_discovery_eureka_clients)
  + `Eureka`是`Netflix`开源的一款提供服务注册和发现功能的产品，也是`springcloud`体系中最重要最核心的组件之一
       管理各种服务功能包括服务的注册、发现、熔断、负载、降级等，比如dubbo admin后台的各种功能
  + ![](http://note.youdao.com/yws/api/personal/file/363A48A0894F43C09ACC79C0BD27835D?method=download&shareKey=ad2658e2fdf3a7fcf960becd48d887ab)
  + Eureka Server：提供服务注册和发现
  + Service Provider：服务提供方，将自身服务注册到Eureka，从而使服务消费方能够找到
  + Service Consumer：服务消费方，从Eureka获取注册服务列表，从而能够消费服务
  + 客户端与服务端交互的默认地址：`http://localhost:8761/eureka`，多个地址可使用 , 分隔(注意：本公司的端口号注册地址为：http:eureka.daydao.com/eureka)
#### EUREKA优缺点
  + 注册中心最基本的两个需求
    + 数据一致性需求：在分布式系统中，只要注册中心在SLA承诺的时间内将数据收敛到一致状态(即满足最终一致性)，那么注册中心以最终一致性的模型设计在生产实践中完全可以接收
    + 分区容忍及可用性需求分析：注册中心不能因为自身的任何原因破坏服务之前本身的可连通性，这是注册中心设计应该遵循的铁律
  
  + zookeeper
    + 优点
      + 实现CAP定理中的CA，保证获取的数据一定是正确的
      + 提供通知机制，保证数据发生变化一定能感知到
    + 缺点
      + ZooKeeper 的写并不是可扩展的，不可以通过加节点解决水平扩展性问题
      + 使用 ZooKeeper 作为服务注册中心时，服务的健康检测常利用 ZooKeeper 的 Session 活性 Track 机制 以及结合 Ephemeral ZNode 的机制，简单而言，就是将服务的健康监测绑定在了 ZooKeeper 对于 Session 的健康监测上，或者说绑定在 TCP 长链接活性探测上了，比如rpc是自己有一个定时器专门检查服务状态，并不是完全依靠zk的活性检查机制，再比如eureka是各自服务端通过ping进行活性检查
      + 基于zk的服务发现方案，严重依赖zk提供的长连接/session管理，ephemeral znode，event&notification，ping机制，而我仅仅做服务发现，但是要理解那么多核心的机制原理，成本太过高
      + 如果zk宕机，那么导致整个业务线无法正常运行，原始的zk并未提供缓存服务信息等特性，需要客户端自行实现，比如dubbo就实现了zk的缓存，eureka自身也实现了一份缓存，但是如果有些数据是在请求前并未缓存，那么也将导致此次请求失败
      + 非常依赖网络，如果网络出现波动，将会丢弃当前请求，从而导致服务请求失败

  + eureka
    + 优点
      + 实现CAP定理中的AP
      + 对等协议，服务宕机不影响业务方功能，仅仅会存在过时数据
      + 内置心跳机制，负载功能，缓存机制，无需业务方自行开发
      + 出现网络分区时，eureka有自我保护功能，保证能持续响应客户端请求
    + 缺点
      + 社区已经不再维护
      + 最高可达到2min时间的数据延迟，或者由于网络分区导致一直获取错误的数据
      + 并不存在通知机制，即大部分情况下，服务的上下线都会有一定的感应延迟，具体时间取决于配置
      + 如果eureka服务端都宕机，会导致在eureka宕机的时间段端内，重新部署的服务或者服务路由缓存数据过期后，导致后续的请求全部失效
      + 阅端拿到的是服务的全量的地址：这个对于客户端的内存是一个比较大的消耗，特别在多数据中心部署的情况下，某个数据中心的订阅端往往只需要同数据中心的服务提供端即可
      + pull 模式：客户端采用周期性向服务端主动 pull 服务数据的模式（也就是客户端轮训的方式），这个方式存在实时性不足以及无谓的拉取性能消耗的问题
      + 一致性协议：Eureka 集群的多副本的一致性协议采用类似“异步多写”的 AP 协议，每一个 server 都会把本地接收到的写请求（register/heartbeat/unregister/update）发送给组成集群的其他所有的机器（Eureka 称之为 peer），特别是 hearbeat 报文是周期性持续不断的在 client->server->all peers 之间传送；这样的一致性算法，导致了如下问题
        + 每一台 Server 都需要存储全量的服务数据，Server 的内存明显会成为瓶颈
        + 当订阅者却来越多的时候，需要扩容 Eureka 集群来提高读的能力，但是扩容的同时会导致每台 server 需要承担更多的写请求，扩容的效果不明显
        + 组成 Eureka 集群的所有 server 都需要采用相同的物理配置，并且只能通过不断的提高配置来容纳更多的服务数据
      + eureka2准备解决eureka中哪些问题？
        + 数据推送从 pull 走向 push 模式，并且实现更小粒度的服务地址按需订阅的功能
        + 读写分离：写集群相对稳定，无需经常扩容；读集群可以按需扩容以提高数据推送能力(即少量的server进行写，大量的server仅同步数据，提供读操作)
  + `eureka`与`zookeeper`对比：
     + `eureka`与`zookeeper`相比，`eureka`是属于拉模式，而`zookeeper`属于推模式，所以在时效上，`eureka`响应相对比`zookeeper`慢，但是也导致`zookeeper`服务端的压力比`eureka`大很多
     + `Zookeeper保证CP` ：当向注册中心查询服务列表时，我们可以容忍注册中心返回的是几分钟以前的注册信息，但不能接受服务直接down掉不可用。也就是说，
        服务注册功能对可用性的要求要高于一致性。但是zk会出现这样一种情况，当master节点因为网络故障与其他节点失去联系时，剩余节点会重新进行leader选举。
        问题在于，选举leader的时间太长，30 ~ 120s, 且选举期间整个zk集群都是不可用的，这就导致在选举期间注册服务瘫痪。在云部署的环境下，
        因网络问题使得zk集群失去master节点是较大概率会发生的事，虽然服务能够最终恢复，但是漫长的选举时间导致的注册长期不可用是不能容忍的
     + `Eureka保证AP` : Eureka看明白了这一点，因此在设计时就优先保证可用性。Eureka各个节点都是平等的，几个节点挂掉不会影响正常节点的工作，剩余的节点依然可以提供注册和查询服务。
        而Eureka的客户端在向某个Eureka注册或时如果发现连接失败，则会自动切换至其它节点，只要有一台Eureka还在，就能保证注册服务可用(保证可用性)，只不过查到的信息可能不是最新的(不保证强一致性)。
        除此之外，Eureka还有一种自我保护机制，如果在15分钟内超过85%的节点都没有正常的心跳，那么Eureka就认为客户端与注册中心出现了网络故障，此时会出现以下几种情况：
        1. Eureka不再从注册列表中移除因为长时间没收到心跳而应该过期的服务
        2. Eureka仍然能够接受新服务的注册和查询请求，但是不会被同步到其它节点上(即保证当前节点依然可用)
        3. 当网络稳定时，当前实例新的注册信息会被同步到其它节点中
        因此， Eureka可以很好的应对因网络故障导致部分节点失去联系的情况，而不会像zookeeper那样使整个注册服务瘫痪。
  + consul
    + 优点
      + 实现CAP定理中的CA，但是与ZK不同的是在选举期间或者出现分区时允许客户端读取旧数据
      + 实时性非常高，几乎不存在数据延迟
      + 读线性扩展、内置心跳机制、负载功能、客户端缓存
    + 缺点
      + 因为是CA，所以跟zk一样，不可以通过加节点解决水平写扩展问题

  + 引用
    + [阿里巴巴为什么不用zookeeper做服务注册发现](https://mp.weixin.qq.com/s?__biz=MzI4MTY5NTk4Ng==&mid=2247489041&idx=1&sn=b58745994c0c98662e2330c966b5036f&chksm=eba4158cdcd39c9acc4a5069b119329147a0f5d0d118e3b49a6747e7753fe1246a82a1d8d810&mpshare=1&scene=1&srcid=0928B3tOJgQtlI6zO3ovo320#rd)
    + [阿里巴巴新开源项目Nacos发布第一个版本](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651008418&idx=1&sn=5b1dbeca0603fc70c85569426eec87f9&chksm=bdbed5f18ac95ce78f89069c6a5435e91c3b67774c6ec073ccc7c1097492fe3b8e4040450dc4&mpshare=1&scene=1&srcid=0928NL4G67gLpRfy9wLFYcQX#rd)
    + [Eureka 2.0开源停止？看看阿里自研服务注册中心产品ConfigServer](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651008155&idx=1&sn=4846cddb6c9627ee0ec2f3c699c0b06c&chksm=bdbed4c88ac95dde2cf0f62286ad8936122f0cea8a718acb8c288e0b1977cdfcaacd0695d85a&mpshare=1&scene=1&srcid=09280HyI2XWF6k837MgLniN5#rd)

#### eureka 一些基本配置：[所有配置说明传送门](http://cloud.spring.io/spring-cloud-static/Finchley.M2/#_appendix_compendium_of_configuration_properties)
+ `eureka.server.eviction-interval-timer-in-ms` ：服务端自动移除过期的客户端(以毫秒为单位，默认是60秒)，如果在网络不稳定的情况，可以适当提高当前值(以当前时间间隔检查并移除过期的客户端，判断是否过期由`eureka.instance.lease-expiration-duration-in-seconds`确定)
   + `eureka.server.enable-self-preservation` ：是否开启自我保护模式，默认为`true`。默认情况下，如果Eureka Server在一定时间内没有接收到某个微服务实例的心跳，Eureka Server将会注销该实例（默认90秒）。
       但是当网络分区故障发生时，微服务与Eureka Server之间无法正常通信，以上行为可能变得非常危险了——因为微服务本身其实是健康的，此时本不应该注销这个微服务。Eureka通过“自我保护模式”来解决这个问题——
       当Eureka Server节点在短时间内丢失过多客户端时（可能发生了网络分区故障），那么这个节点就会进入自我保护模式。一旦进入该模式，Eureka Server就会保护服务注册表中的信息，不再删除服务注册表中的数据（也就是不会注销任何微服务）。
       当网络故障恢复后，该Eureka Server节点会自动退出自我保护模式。综上，自我保护模式是一种应对网络异常的安全保护措施。它的架构哲学是宁可同时保留所有微服务（健康的微服务和不健康的微服务都会保留），
       也不盲目注销任何健康的微服务。使用自我保护模式，可以让Eureka集群更加的健壮、稳定。(如果出现当前情况，则会在页面提示：`EMERGENCY! EUREKA MAY BE INCORRECTLY CLAIMING INSTANCES ARE UP WHEN THEY'RE NOT.
       RENEWALS ARE LESSER THAN THRESHOLD AND HENCE THE INSTANCES ARE NOT BEING EXPIRED JUST TO BE SAFE`)，但是如果真的是突然大量的服务宕机，那么就会出现服务调用大量失败，情况严重可能会导致雪崩效应
    + `spring.application.name` ： 客户端或者服务端显示的唯一名称，用于区别各个业务
    + `eureka.client.serviceUrl.defaultZone` ： 客户端向服务端发送注册请求地址，注意端口号要跟tomcat端口号一致
    + `eureka.client.register-with-eureka` ： 表示是否将自己注册到`Eureka Server`，默认为`true`(如果`Eureka Server`是非集群环境，则改为`false`)
    + `eureka.client.fetch-registry` ：  表示是否从`Eureka Server`获取注册信息，默认为`true`(如果`Eureka Server`是非集群环境，则改为`false`)
    + `eureka.instance.lease-expiration-duration-in-seconds` ：表示eureka server至上一次收到client的心跳之后，等待下一次心跳的超时时间，在这个时间内若没收到下一次心跳，则将移除该客户端(默认90秒)，如果该值太大，则很可能将流量转发过去的时候，该instance已经不存活了；如果该值设置太小了，则instance则很可能因为临时的网络抖动而被摘除掉；该值至少应该大于`lease-renewal-interval-in-seconds`
   + `eureka.instance.lease-renewal-interval-in-seconds` ：客户端发送心跳给服务端的频率。如果在`lease-expiration-duration-in-seconds`后，服务端没有收到客户端的心跳，
        则将移除当前客户端。另外，如果当前客户端实现了`HealthCheckCallback`，并决定让自己`unavailable`的话，则该客户端也不会接收到流量(默认30秒)
     + `eureka.instance.lease-renewal-interval-in-seconds`与`eureka.instance.lease-expiration-duration-in-seconds`是配置在客户端，而不是服务端，也就是说服务端针对每个不同的客户端实现不同的移除策略
   + `eureka.client.registry-fetch-interval-seconds` ：客户端从服务端获取注册信息的频率(默认30秒)，如果消费者对提供者要求比较高的成功率，则降低这个时间
   + `eureka.client.eureka-server-total-connections` ：客户端对所有服务端最大的连接数(默认200)，
   + `eureka.client.eureka-server-total-connections-per-host` ：客户端针对单个服务端最大的连接数(默认50)
   + `eureka.client.eureka-server-read-timeout-seconds` ：客户端发送请求到服务端的超时时间(默认8秒)
   + `eureka.client.eureka-server-connect-timeout-seconds` ：客户端与服务端建立连接的超时时间(默认5秒)
   + `eureka.client.eureka-connection-idle-timeout-seconds` ：客户端连接最大空闲时间(客户端之间的交互也是`http`长连接，超过设置的空闲时间自动回收,默认30秒)
   + `eureka.server.peer-node-connection-idle-timeout-seconds`：集群间连接(心跳检测或者数据同步的`http`连接)最大空闲时间，默认30s
   + `eureka.server.max-time-for-replication`：集群同步最长间隔时间，默认30s
   + `eureka.server.peer-node-read-timeout-ms`：集群间数据同步读写超时时间，如果网络不稳定或者注册的服务数量非常多，或者服务端处理请求速度不够快，这个时间非常重要，如果同步过程中超时会进行重试，会导致无限重试(spring cloud默认200ms)
     + 集群间同步接口：`/eureka/peerreplication/batch/`
     + 同步超时调用端提示内容：`It seems to be a socket read timeout exception, it will retry later. if it continues to happen and some eureka node occupied all the cpu time, you should set property 'eureka.server.peer-node-read-timeout-ms' to a bigger value` 
     + 如果集群某个机器突然重启，对等服务端会发送同步数据到本机，如果对等端发送同步请求成功，则会更新响应的数据。本机会将不存在的服务告诉对等方，对等方接收到信息后，会将不存在的服务想本机重新注册，以保证本机存在所有服务实例。如果对等方同步超时，那么会尝试重试，直到成功，如果一直失败，那么本机就会一直存在着错误的数据，而且对等方也会一直重试导致死循环。对等方会提示如上错误信息，本机会无限提示如下错误信息：`Not Found (Renew): SPRING-CLOUD-TUTORIAL - spring-cloud-tutorial:d183d`和`DS: Registry: lease doesn't exist, registering resource: SPRING-CLOUD-TUTORIAL - spring-cloud.tutorial:9353c`
#### 集群部署方式
   + `eureka server`也设计成属于`client`，实现集群时，需要将自己作为客户端向其它服务端注册。
   + `eureka`通过`spring.application.name`是否相同来确定多个服务间是否属于集群模式
   + `eureka`通过`eureka.instance.hostname`与`serviceUrl`中的`host`是否相同来确定是自身服务还是远程服务。
      如果`eureka.instance.hostname`与配置的`serviceUrl`相同，则认为是自身服务，则自动移除当前`URL`。所以在配置集群时候，可以把所有的
      服务地址都配置一起加上去，让`eureka`去做过滤
     + 如果是以`IP`方式实现集群，那么需要开启`prefer-ip-address`，`eureka`获取`hostname`的时候，会自动转化为`IP`,并且`serviceUrl`也需要以`IP`的方式配置
     + 如果`eureka`以域名的方式进行注册，需要在`/etc/hosts`上配置相关的域名
   + 如果发布成功，则可以通过控制台查看`available-replicas`是否有期望的服务地址
   +  
           ----------cluster1 conf
                 eureka:
                   instance:
                     hostname: eureka.tutorial
                   client:
                     serviceUrl:
                       defaultZone: http://eureka.tutorial.backup:8762/eureka/
                 spring:
                   application:
                     name: eureka-tutorial-application
           ----------cluster2 conf
                        eureka:
                          instance:
                            hostname: eureka.tutorial.backup
                          client:
                            serviceUrl:
                              defaultZone: http://eureka.tutorial:8761/eureka/
                        spring:
                          application:
                            name: eureka-tutorial-application      

  + 客户端通过配置多个地址实现`HA`：
      
          eureka:
            client:
              serviceUrl:
                defaultZone: http://eureka.tutorial:8761/eureka/,http://eureka.tutorial.backup:8762/eureka/

#### EUREKA集群策略
  + 客户端交互：客户端仅与其中的一台服务器发送心跳检测，其它的服务器负责更新数据，默认是按照`defaultZone`定义的先后顺序向服务器发送心跳检测
  + 服务稳定性：
    + 服务器与客户端之间，服务器与服务器之间的数据交互和心跳检测，都是`http`长连接，内部有个线程专门负责监控链接情况，所以消耗比较小。
    + 服务器需要控制连接数量，防止出现主从模式(即一台服务器负责所有的客户端连接，另外的服务器仅仅是作为备用服务器)，所以在配置时，多个服务器地址最好是分区的(`zone node`)，
      按最短，最近路由原则。如果在同一个分区，那么客户端也需要负载轮训服务端
  + 服务性能：不论客户端与服务端交互，还是服务端与服务端交互，还是客户端与客户端等交互，都是使用`http`长连接模式，所以性能比普通的`http`短连接高很多，
可以通过设置`eureka.client.eureka-connection-idle-timeout-seconds`/`eureka.server.peer-node-connection-idle-timeout-seconds`控制连接生存周期         
  + 备份数据策略：集群间会定时的获取对等方数据，然后更新数据
  + 节点宕机策略：如果服务器发生异常(网络异常或者服务器故障)，那么客户端会自动选择其它的服务器再次发送心跳检测，如果检测成功，那么客户端后续将与另外的服务器发生心跳检测
  + 如果是配置了`hystrix`和`ribbon`，那么一定要注意`hystrix`的超时时间大于`ribbon`最大重试次数的超时时间，防止提前进入超时

#### EUREKA延迟测试
  + `eureka`通过以下几个参数控制客户端的存活状态
    + `eureka.server.eviction-interval-timer-in-ms`：默认60s，控制服务端移除过期的客户端间隔，如下图为设置为1000ms的效果
    ![](https://note.youdao.com/yws/api/personal/file/WEBdf85d9374e0be4226697591f8509c82e?method=download&shareKey=1a64c4bb1769882f8a8f85faeb80c365)
    + `eureka.instance.lease-renewal-interval-in-seconds`：默认30s，控制客户端续约时间间隔，如下图为设置20s的效果
    ![](https://note.youdao.com/yws/api/personal/file/WEB1fdcc0072ecef09f6a5b63cd859a8065?method=download&shareKey=3fb947b41b8b1832661573f98d078554)
    + `eureka.instance.lease-expiration-duration-in-seconds`：默认90s，控制客户端过期时间间隔
    + `eureka.server.response-cache-update-interval-ms`: 默认30s，服务端更新缓存时间间隔，配合use-read-only-response-cache一起使用(这个缓存并不会被刷新，只能自动过期，也就是说，如果开启的话，默认就是存在最大30s的延迟)
    + `eureka.server.response-cache-auto-expiration-in-seconds`:  默认180s，服务端缓存自动过期时间(eureka一级缓存，如果有服务上下线等状态更新操作，会以服务名称为维度刷新缓存，如果服务开启二级缓存，那么这个缓存会作为一级缓存为二级缓存服务)
    + `eureka.server.use-read-only-response-cache`：默认为true，表示开启只读缓存。eureka采用的是二级缓存策略，一个是一级读写高速缓存(response-cache-auto-expiration-in-seconds)，另一个是二级只读缓存(response-cache-update-interval-ms)，客户端首先会读取二级缓存，如果二级缓存未获取到再去读取一级缓存，然后存储到二级缓存，如果数据不经常发生变化的话，那么命中率会极高，如果数据经常变动，而已对客户端时间比较敏感，可以关闭二级缓存
    + `eureka.client.registry-fetch-interval-seconds`：默认30s，eureka客户端数据刷新间隔，客户端维护了一份缓存数据，防止每次都需要向服务端获取数据(eureka并未实现推送功能，所以数据变动并未通知到客户端，需要客户端主动更新)
    + `Ribbon.ServerListRefreshInterval`：默认30s，`eureka`通过`ribbon`来实现了负载均衡，而ribbon也有一个缓存，防止每次向客户端获取数据
  + 在单机情况下，eureka客户端上下线时，延迟大小
    + 客户端会定期向服务端发送心跳进行续约(时间间隔为`lease-renewal-interval-in-seconds`)，发送成功后，服务端会更新客户端过期时间(过期时间=当前时间+`lease-expiration-duration-in-seconds`)
    + 服务端也会定期的清理过期的客户端(时间间隔为`eviction-interval-timer-in-ms`)，只要超过客户端过期时间+`lease-expiration-duration-in-seconds`时间后，客户端会被服务端移除，通过续约和清理策略，可以得出服务端正常情况下移除客户端的时间为：`eviction-interval-timer-in-ms+lease-expiration-duration-in-seconds*2`
    + 但是由于`eureka client`在第一次注册的时候，过期时间并未增加`lease-expiration-duration-in-seconds`时长，导致了注册跟续约两次的时间并不相同，如果在`lease-renewal-interval-in-seconds>lease-expiration-duration-in-seconds`时，而且客户端在`eviction-interval-timer-in-ms`时间内未执行续约操作的话，那么服务器就会移除当前客户端，导致客户端一直重新注册，产生了服务端移除客户端，客户端重新注册这种循环效应(这个bug，eureka并不打算解决，这个可以在`com.netflix.eureka.lease.Lease#isExpired(long)`注释中找到)
    + 所以客户端在非优雅下线时，服务端移除客户端的延迟的范围为在`0`和`eviction-interval-timer-in-ms+lease-expiration-duration-in-seconds*2`之间，如果`eviction-interval-timer-in-ms`设置的太小，那么服务端的压力会变大，`lease-expiration-duration-in-seconds`这个参数设置的太小，那么会导致客户端经常下线，如果对服务下线不是很敏感或者gc时间可能比较长或者网络不是很畅通的情况下，最好是把时间设置的长一点。如果服务上下线比较敏感，那么可以缩小这个值，并且相应的缩小`lease-renewal-interval-in-seconds`值，带来的缺点就是网络交互比较频繁，可能存在误删客户端操作。
      + 客户端非优雅下线后(如直接`kill -9`)，由图1可知，服务端并未感知到客户端已经下线，而是会继续保留当前客户端，直到客户端达到过期时间而被移除
      + 客户端优雅下线后，由下图可知，服务端会感知到客户端已经下线，而且会移除当前客户端和服务端缓存
      ![](https://note.youdao.com/yws/api/personal/file/WEBa3829b670c489e2a2976c5080ea93a9f?method=download&shareKey=210b077bd0fe074ff6e0425926fb3ce5)
    + `eureka`为了提高性能，将客户端数据进行了缓存，缓存时间由上面几个参数控制，而且是一个二级缓存策略，当客户端状态改变、上线、下线等(缓存是由`invalidateCache`方法控制，由下图可知，在客户端下线等操作后会调用过期方法)，一级缓存会立刻刷新数据，二级缓存则会等待在`response-cache-update-interval-ms`时间内刷新缓存
    ![](https://note.youdao.com/yws/api/personal/file/WEB9a153382eb477f3f060d34ce5322f10e?method=download&shareKey=739307c2d21ba1680f2a7ef8d9f9ef04)
    + 客户端需要获取其它客户端数据时，因为存在`registry-fetch-interval-seconds`、`Ribbon.ServerListRefreshInterval`两个参数，所以最大也会有当前参数时间之和的时间差
    + 总结：
      1. 客户端上线会立刻被服务端感知到，客户端是优雅下线，也会立刻被服务端感知到，并不会存在延迟问题。而如果客户端并非优雅下线，那么服务端会等到客户端达到过期后才下线当前客户端。如果出现网络分区或者客户端长时间GC，也有可能导致服务端误提客户端，但是客户端回复正常后，还是会继续向服务端注册服务。
      2. 因为服务端存在缓存的原因，如果开启`use-read-only-response-cache`，那么也会存在最大`response-cache-update-interval-ms`延迟，如果对服务时间要求比较高，可以关闭此参数
      3. 如果客户端是优雅上下线，那么当前客户端获取对等客户端错误数据最大的延迟在`registry-fetch-interval-seconds+Ribbon.ServerListRefreshInterval+response-cache-update-interval-ms`之间；如果对等客户端并非优雅下线，那么最大的时间差还需要加上`eviction-interval-timer-in-ms+lease-expiration-duration-in-seconds*2`
  + eureka过期客户端代码
      
                 /**
                 * 第一次注册到eureka server时候，注册的lastUpdateTimestamp没有增加duration
                 */
                public Lease(T r, int durationInSecs) {
                    holder = r;
                    registrationTimestamp = System.currentTimeMillis();
                    lastUpdateTimestamp = registrationTimestamp;
                    duration = (durationInSecs * 1000);
                
                }
                 
                /**
                 * Checks if the lease of a given {@link com.netflix.appinfo.InstanceInfo} has expired or not.
                 *
                 * Note that due to renew() doing the 'wrong" thing and setting lastUpdateTimestamp to +duration more than
                 * what it should be, the expiry will actually be 2 * duration. This is a minor bug and should only affect
                 * instances that ungracefully shutdown. Due to possible wide ranging impact to existing usage, this will
                 * not be fixed.
                 *
                 * @param additionalLeaseMs any additional lease time to add to the lease evaluation in ms.
                 * 判断过期的时候是以lastUpdateTimestamp+duration为标准
                 */
                public boolean isExpired(long additionalLeaseMs) {
                    return (evictionTimestamp > 0 || System.currentTimeMillis() > (lastUpdateTimestamp + duration + additionalLeaseMs));
                }
                 
                /**
                 * Renew the lease, use renewal duration if it was specified by the
                 * associated {@link T} during registration, otherwise default duration is
                 * {@link #DEFAULT_DURATION_IN_SECS}.
                 * 续约的时候lastUpdateTimestamp增加了duration
                 */
                public void renew() {
                    lastUpdateTimestamp = System.currentTimeMillis() + duration;
                
                }
  
  + 集群环境下，客户端上线下存在的延迟
    + 集群环境下，eureka内部通过一个叫做`TaskBatchingWorker-targer`的线程组进行数据同步(eureka默认开启20个线程，可以通过max-threads-for-peer-replication参数控制大小)
    + 客户端向其中一个服务端注册或者续约后，服务端会将当前客户端数据加入到一个队列中，然后由`TaskBatchingWorker-target`线程同步到其它的服务端，最小间隔在500ms之内(由`PeerEurekaNode#MAX_BATCHING_DELAY_MS`控制)，每次最多同步`250`条数据(由`PeerEurekaNode#BATCH_SIZE`控制)，所以理论上是不存在数据延迟的
    + 由eureka服务端的同步规则可知，其实集群间的数据保持一致的思路非常简单，就是一个客户端向其中一个服务端注册，服务端作为当前客户端的代理向另外一个服务端注册，从而达到所有的服务端数据都保持一致的效果。从这个规则中也可以得到相应的结果是，集群间在管理客户端服务上下线跟单机服务管理服务端上下线效果一样的 
    + 我们可以通过抓包查看数据是否存在延迟，如下图，客户端配置了`lease-renewal-interval-in-seconds：100`，而且抓包中看到的数据确实在100s间隔进行了数据的同步。因为服务端并未配置`lease-renewal-interval-in-seconds`参数，默认未`30s`，表现的现象也是符合预期的
    ![](https://note.youdao.com/yws/api/personal/file/WEBc2517e1a58aaeba5cf70de4598bfd287?method=download&shareKey=5a65b19fe8996a9d642fb0077a2fdf4a)
    + 为了证明集群间管理客户端上下线跟单机客户端管理一致，我们也可以通过抓包分析，通过下图可知，我在客户端启动的时候是客户查询到同步数据，而直接kill客户端后，并未发现服务端把过期的数据同步到其它的服务端，而是由各自服务端自行控制
    ![](https://note.youdao.com/yws/api/personal/file/WEB1326c5c9e908e52b06acbbfed17197b0?method=download&shareKey=715ac0a5e373f24738bd2b546e2cce62)
    + 客户端下线后，服务端会立刻把下线的客户端数据同步到其它的服务端，保证数据一致性(由下图可知)
    ![](https://note.youdao.com/yws/api/personal/file/WEB269be3137868d7c4bbc175cc0323fe3b?method=download&shareKey=3a73638edac6630cf9ac50f647d4f642)