#### EUREKA延迟测试
  + `eureka`通过以下几个参数控制客户端的存活状态
    + `eureka.server.eviction-interval-timer-in-ms`：默认60s，控制服务端移除过期的客户端间隔，如下图为设置为1000ms的效果
    ![](https://note.youdao.com/yws/api/personal/file/WEBdf85d9374e0be4226697591f8509c82e?method=getImage&version=7066&cstk=mD7szccR)
    + `eureka.instance.lease-renewal-interval-in-seconds`：默认30s，控制客户端续约时间间隔，如下图为设置20s的效果
    ![](https://note.youdao.com/yws/api/personal/file/WEB1fdcc0072ecef09f6a5b63cd859a8065?method=getImage&version=7067&cstk=mD7szccR)
    + `eureka.instance.lease-expiration-duration-in-seconds`：默认90s，控制客户端过期时间间隔
    + `eureka.server.response-cache-update-interval-ms`: 默认30s，服务端更新缓存时间间隔，配合`use-read-only-response-cache`一起使用
    + `eureka.server.response-cache-auto-expiration-in-seconds`: 默认180s，服务端缓存自动过期时间
    + `eureka.server.use-read-only-response-cache`：目前采用的是二级缓存策略，一个是读写高速缓存过期策略，另一个没有过期只有只读缓存，默认为true，表示只读缓存，开启后，如果数据不经常发生变化的话，那么命中率会极高，如果数据经常变动，而已对客户端时间比较敏感，可以关闭二级缓存
    + `eureka.client.registry-fetch-interval-seconds`：默认30s，eureka客户端数据刷新间隔，客户端维护了一份缓存数据，防止每次都需要向服务端获取数据(eureka并未实现推送功能，所以数据变动并未通知到客户端，需要客户端主动更新)
    + `Ribbon.ServerListRefreshInterval`：默认30s，`eureka`通过`ribbon`来实现了负载均衡，而ribbon也有一个缓存，防止每次向客户端获取数据
  + 在单机情况下，eureka客户端上下线时，延迟大小
    + 客户端会定期向服务端发送心跳进行续约(时间间隔为`lease-renewal-interval-in-seconds`)，发送成功后，服务端会更新客户端过期时间(过期时间=当前时间+`lease-expiration-duration-in-seconds`)
    + 服务端也会定期的清理过期的客户端(时间间隔为`eviction-interval-timer-in-ms`)，只要超过客户端过期时间+`lease-expiration-duration-in-seconds`时间后，客户端会被服务端移除，通过续约和清理策略，可以得出服务端正常情况下移除客户端的时间为：`eviction-interval-timer-in-ms+lease-expiration-duration-in-seconds*2`
    + 但是由于`eureka client`在第一次注册的时候，过期时间并未增加`lease-expiration-duration-in-seconds`时长，导致了注册跟续约两次的时间并不相同，如果在`lease-renewal-interval-in-seconds>lease-expiration-duration-in-seconds`时，而且客户端在`eviction-interval-timer-in-ms`时间内未执行续约操作的话，那么服务器就会移除当前客户端，导致客户端一直重新注册，产生了服务端移除客户端，客户端重新注册这种循环效应(这个bug，eureka并不打算解决，这个可以在`com.netflix.eureka.lease.Lease#isExpired(long)`注释中找到)
    + 所以客户端在非优雅下线时，服务端移除客户端的延迟的范围为在`0`和`eviction-interval-timer-in-ms+lease-expiration-duration-in-seconds*2`之间，如果`eviction-interval-timer-in-ms`设置的太小，那么服务端的压力会变大，`lease-expiration-duration-in-seconds`这个参数设置的太小，那么会导致客户端经常下线，如果对服务下线不是很敏感或者gc时间可能比较长或者网络不是很畅通的情况下，最好是把时间设置的长一点。如果服务上下线比较敏感，那么可以缩小这个值，并且相应的缩小`lease-renewal-interval-in-seconds`值，带来的缺点就是网络交互比较频繁，可能存在误删客户端操作。
      + 客户端非优雅下线后(如直接`kill -9`)，由图1可知，服务端并未感知到客户端已经下线，而是会继续保留当前客户端，直到客户端达到过期时间而被移除
      + 客户端优雅下线后，由下图可知，服务端会感知到客户端已经下线，而且会移除当前客户端和服务端缓存
      ![](https://note.youdao.com/yws/api/personal/file/WEBa3829b670c489e2a2976c5080ea93a9f?method=getImage&version=7065&cstk=mD7szccR)
    + `eureka`为了提高性能，将客户端数据进行了缓存，缓存时间由上面几个参数控制，而且是一个二级缓存策略，当客户端状态改变、上线、下线等(缓存是由`invalidateCache`方法控制，由下图可知，在客户端下线等操作后会调用过期方法)，一级缓存会立刻刷新数据，二级缓存则会等待在`response-cache-update-interval-ms`时间内刷新缓存
    ![](https://note.youdao.com/yws/api/personal/file/WEB9a153382eb477f3f060d34ce5322f10e?method=getImage&version=7064&cstk=mD7szccR)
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
    ![](https://note.youdao.com/yws/api/personal/file/WEBc2517e1a58aaeba5cf70de4598bfd287?method=getImage&version=7063&cstk=mD7szccR)
    + 为了证明集群间管理客户端上下线跟单机客户端管理一致，我们也可以通过抓包分析，通过下图可知，我在客户端启动的时候是客户查询到同步数据，而直接kill客户端后，并未发现服务端把过期的数据同步到其它的服务端，而是由各自服务端自行控制
    ![](https://note.youdao.com/yws/api/personal/file/WEB1326c5c9e908e52b06acbbfed17197b0?method=getImage&version=7061&cstk=mD7szccR)
    + 客户端下线后，服务端会立刻把下线的客户端数据同步到其它的服务端，保证数据一致性(由下图可知)
    ![](https://note.youdao.com/yws/api/personal/file/WEB269be3137868d7c4bbc175cc0323fe3b?method=getImage&version=7062&cstk=mD7szccR)