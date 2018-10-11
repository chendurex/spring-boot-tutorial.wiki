
在单机情况下，eureka客户端上下线时，延迟大小测试
eureka通过以下几个参数控制客户端的存活状态
       1.1 eureka.server.eviction-interval-timer-in-ms：默认60s，控制服务端移除过期的客户端间隔，如图1，设置为1000ms的效果

       1.2 eureka.instance.lease-renewal-interval-in-seconds：默认30s，控制客户端续约时间间隔，如图2为设置20s的效果

       1.3 eureka.instance.lease-expiration-duration-in-seconds：默认90s，控制客户端过期时间间隔

       1.4 response-cache-update-interval-ms: 默认30s，服务端更新缓存时间间隔，配合use-read-only-response-cache一起使用
       1.5 response-cache-auto-expiration-in-seconds: 默认180s，服务端缓存自动过期时间
       1.6 use-read-only-response-cache：目前采用的是二级缓存策略，一个是读写高速缓存过期策略，另一个没有过期只有只读缓存，默认为true，表示只读缓存，开启后，如果数据不经常发生变化的话，那么命中率会极高，如果数据经常变动，而已对客户端时间比较敏感，可以关闭二级缓存

       1.7 eureka.client.registry-fetch-interval-seconds：默认30s，eureka客户端数据刷新间隔，客户端维护了一份缓存数据，防止每次都需要向服务端获取数据(eureka并未实现推送功能，所以数据变动并未通知到客户端，需要客户端主动更新)

       1.8 Ribbon.ServerListRefreshInterval：默认30s，eureka通过ribbon来实现了负载均衡，而ribbon也有一个缓存，防止每次向客户端获取数据

       1.9 服务端移除过期客户端规则：客户端会定期向服务端发送心跳，设置参数为eureka.instance.lease-renewal-interval-in-seconds， 发送成功后，服务端会更新过期时间，lastUpdateTimestamp=System.currentTimeMillis()+eureka.instance.lease-expiration-duration-in-seconds 服务端也会定期的清理过期的客户端，时间间隔参数设置为：eureka.server.eviction-interval-timer-in-ms， 清理的规则为：System.currentTimeMillis()>lastUpdateTimestamp+eureka.instance.lease-expiration-duration-in-seconds， 所以服务端正常情况下移除客户端的时间公式为：remove-time<=eureka.server.eviction-interval-timer-in-ms+eureka.instance.lease-expiration-duration-in-seconds*2)， 但是，eureka client第一次注册的时候，lastUpdateTimestamp并未增加duration时长，导致了注册跟续约两次的时间并不相同， 如果eureka.instance.lease-renewal-interval-in-seconds>eureka.instance.lease-expiration-duration-in-seconds时， 而且客户端在eureka.server.eviction-interval-timer-in-ms时间内未执行续约操作的话，那么服务器就会移除当前客户端，导致客户端一直 重新注册，产生了服务端移除客户端，客户端重新注册这种循环效应(这个bug，eureka并不打算解决，这个可以在com.netflix.eureka.lease.Lease#isExpired(long)注释中找到)

      1.10 所以客户端在下线时，延迟的范围为在0和eureka.server.eviction-interval-timer-in-ms+eureka.instance.lease-expiration-duration-in-seconds*2为这两个参数的最大值之和之间，如果eureka.server.eviction-interval-timer-in-ms设置的太小，那么服务端的压力会变大，eureka.instance.lease-expiration-duration-in-seconds这个参数设置的太小，那么会导致客户端经常下线，如果对服务下线不是很敏感或者gc时间可能比较长或者网络不是很畅通的情况下，最好是把时间设置的长一点。如果服务上下线比较敏感，那么可以缩小这个值，并且相应的缩小eureka.instance.lease-renewal-interval-in-seconds值，带来的缺点就是网络交互比较频繁，可能存在误删客户端操作。

      1.11 客户端直接kill后，由图1可知，服务端并未感知到客户端已经下线，而是会继续保留当前客户端，直到客户端达到过期时间而被移除

      1.12 客户端优雅下线后，由图3可知，服务端会感知到客户端已经下线，而且会移除当前客户端和服务端缓存

      1.13 eureka为了提高性能，将客户端数据进行了缓存，缓存时间由上面几个参数控制，而且是一个二级缓存策略，当客户端状态改变、上线、下线等(由图4可知)，一级缓存会立刻刷新数据，二级缓存则会等待在response-cache-update-interval-ms时间内刷新缓存

      1.14 客户端需要获取其它客户端数据时，因为存在eureka.client.registry-fetch-interval-seconds、 Ribbon.ServerListRefreshInterval两个参数，所以最大也会有当前参数时间之和的时间差

       总结：1. 客户端上线会立刻被服务端感知到，客户端是优雅下线，也会立刻被服务端感知到，并不会存在延迟问题。而如果客户端并非优雅下线，那么服务端会等到客户端达到过期后才下线当前客户端。如果出现网络分区或者客户端长时间GC，也有可能导致服务端误提客户端，但是客户端回复正常后，还是会继续向服务端注册服务。
                   2. 因为服务端存在缓存的原因，如果开启use-read-only-response-cache，那么也会存在最大response-cache-update-interval-ms延迟，如果对服务时间要求比较高，可以关闭此参数
                   3. 如果客户端是优雅上下线，那么获取错误数据最大的时间在eureka.client.registry-fetch-interval-seconds+Ribbon.ServerListRefreshInterval+response-cache-update-interval-ms之内；如果客户端并非优雅下线，那么最大的时间差还需要加上eureka.server.eviction-interval-timer-in-ms+eureka.instance.lease-expiration-duration-in-seconds*2

基础设施管理 > eureka基础功能测试 > 11.png
                                                                                                                                     图1
基础设施管理 > eureka基础功能测试 > 2.png

                                                                                                                                    图2
基础设施管理 > eureka基础功能测试 > 企业微信截图_20181010164307.png

                                                                                                                                          图3

基础设施管理 > eureka基础功能测试 > x.png

                                                                                                               图4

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



集群环境下，客户端上线下存在的延迟。
    1.1 集群环境下，eureka内部通过一个叫做`TaskBatchingWorker-targer`的线程进行数据同步(eureka默认开启20个线程，可以通过max-threads-for-peer-replication参数控制大小)。

    1.2 客户端向其中一个服务端注册或者续约后，服务端会将当前客户端数据加入到一个队列中，然后由`TaskBatchingWorker-target`线程同步到其它的服务端，最小间隔在500ms之内(由PeerEurekaNode#MAX_BATCHING_DELAY_MS控制)，每次最多同步250条数据(由PeerEurekaNode#BATCH_SIZE控制)，所以理论上是不存在数据延迟的

    1.3 由eureka服务端的同步规则可知，其实集群间的数据保持一致的思路非常简单，就是一个客户端向其中一个服务端注册，服务端作为当前客户端的代理向另外一个服务端注册，从而达到所有的服务端数据都保持一致的效果。从这个规则中也可以得到相应的结果是，集群间在管理客户端服务上下线跟单机服务管理服务端上下线效果一样的 

    1.4 我们可以通过抓包查看数据是否存在延迟，如图3，客户端配置了lease-renewal-interval-in-seconds：100，而且抓包中看到的数据确实在100s间隔进行了数据的同步。因为服务端并未配置lease-renewal-interval-in-seconds参数，默认未30s，表现的现象也是符合预期的

    1.5 为了证明集群间管理客户端上下线跟单机客户端管理一致，我们也可以通过抓包分析，通过图4可知，我在客户端启动的时候是客户查询到同步数据，而直接kill客户端后，并未发现服务端把过期的数据同步到其它的服务端，而是由各自服务端自行控制

    1.6 客户端下线后，服务端会立刻把下线的客户端数据同步到其它的服务端，保证数据一致性(由图6可知)

基础设施管理 > eureka基础功能测试 > vvv.png

                  图4

基础设施管理 > eureka基础功能测试 > ssss.png

                                                                                                                                                                                                  图5

基础设施管理 > eureka基础功能测试 > a.png

                                                                                                                                                                                               图6



                                                            