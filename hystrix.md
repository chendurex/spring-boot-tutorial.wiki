#### Hystrix
  + 声明：文档中的描述是以`spring cloud`集成`hystrix`而叙述，有些功能是`hystrix`本身有的，但是由于`spring cloud`集成原因而导致局限
  + 如何使用或者避免`fallback`
    + 如果系统抛出非预期的异常，那么就会`fallback`，[(点击查看`Hystrix`定义的异常列表)](https://github.com/Netflix/Hystrix/wiki/How-To-Use#execution-exception-types)
    + 除了`HystrixBadRequestException`异常，所有的其它异常都会被`metrics`监控，然后触发`fallback`策略。所以，一般的参数错误等需要将错误包装成
     `HystrixBadRequestException`，或者自定义`no fallback exception`，然后再通过`getCause`获取信息，这样就不会被统计到`metrics`错误信息中，也就不会触发`fallback`
    + `feign`开启重试功能后，默认超时是会重试的，但是因为`hystrix`也有一个超时器(`execution.isolation.thread.timeoutInMilliseconds`)，如果`feign`超时时间小于`hystrix`的超时时间，那么会导致`hystrix`直接将当前请求作为`fallback`处理，导致重试功能失效。所以需要正确配置超时时间，如`retryNumber*feignTimeout<hystrixTimeout`
    + `Hystrix fallback`策略：先获取缓存，如果缓存没有再提供默认(请注意：我指的是`fallback`策略，正常情况下，
      需要远程调用数据则远程调用，除非缓存数据对业务影响不大，而且在一定的时效能更新缓存，也可以先从缓存获取数据，但是感觉这个功能非常的鸡肋，即没有缓存失效功能，而且还需要在另外一个方法中清理缓存)，[使用方式传送门](https://www.cnblogs.com/happyflyingpig/p/8119754.html)
    + 业务方仅需在`fallback`方法中，添加一个`Throwable`参数，就可以获取错误信息
  + [服务端属性配置传送门](https://github.com/Netflix/Hystrix/wiki/Configuration)(注意：`spring`与`hystrix`的属性`key`可能不一样，
     `spring key`可以通过`HystrixPropertiesManager`类查看，`netflix key` 通过`HystrixCommandProperties`查看，这里我以`spring key`的形式进行说明)
    + `fallback.enabled`：是否开启`fallback`，默认`true` 
    + `execution`配置参数 
      + `execution.isolation.strategy`：执行策略，默认是`THREAD` 
      + `execution.isolation.thread.timeoutInMilliseconds`：设置线程执行超时时间，默认`1`秒
      + `execution.timeout.enabled`：是否开启超时，默认`true`  
      + `execution.isolation.thread.interruptOnTimeout`：到了超时时间后，是否调用`interrupt`方法，默认`true`
      + `execution.isolation.semaphore.maxConcurrentRequests`：在开启`semaphore`模式下最大并发调用，默认10
    + `semaphore`模式：由于`semaphore`模式用的比较少，而且目前发现流控方面有一点问题，暂时不深入研究
    + 熔断器配置参数：因为`spring cloud`配合`feign`在客户端方面的支持局限太过严重(仅仅支持`fallback`)，导致熔断功能大打折扣，几乎无用武之地(`todo`下列参数还未测试)
      + `circuitBreaker.enabled`：是否开启熔断器功能，默认`true`
      + `circuitBreaker.requestVolumeThreshold`：在某个时间段(`metrics.rollingStats.timeInMilliseconds`)失败量达到这个值后开启熔断器，默认`20`个
      + `circuitBreaker.sleepWindowInMilliseconds`：熔断器开启多少时间后，再次接收请求，默认`5`s
      + `circuitBreaker.errorThresholdPercentage`：错误率在某个时间段(`metrics.rollingStats.timeInMilliseconds`)达到多少百分比后，开启熔断器，默认`50`
      + `circuitBreaker.forceOpen`：是否强制开启熔断器，拒绝所有请求，默认`false`
      + `circuitBreaker.forceClosed`：是否强制关闭熔断器，不管是否失败，接收所有请求，默认`false`
    + 数据采集配置参数：  (`todo`下列参数还未测试)
      + `metrics.rollingStats.timeInMilliseconds`：熔断器监控时间段，在这个时间段内出现了熔断阙值，则开启熔断，默认`10s`
      + `metrics.rollingStats.numBuckets`：熔断器监控时间段桶的数量，也就是说，某个时间段被分为多少个桶，每个桶占用多少数据量。比如10s，10个桶，则每个桶占用1s的数据，默认`10s`
      + `metrics.rollingPercentile.enabled`：开启执行时间延迟，以及统计功能，按照百分比的方式展示出来，默认`true`
      + `metrics.rollingPercentile.timeInMilliseconds`：类似`metrics.rollingStats.timeInMilliseconds`，按照这个时间段统计一次数据，默认`60s`
      + `metrics.rollingPercentile.numBuckets`：类似`metrics.rollingStats.numBuckets`，默认6
      + `metrics.rollingPercentile.bucketSize`：设置最多有多少桶，如果超出这个值，则开始进行回滚，覆盖最旧的数据，默认`100`
      + `metrics.healthSnapshot.intervalInMilliseconds`：间隔多少时间计算一次是否开启熔断等功能，如果数据量太大，频率太高会消耗太多cup，默认`50ms`
    + `thread configuration`：线城池配置参数
      + 如果有多个功能使用了同一个线程池，那么哪个线程池先初始化成功，则以哪个线程池为标准。如：`hello`业务仅仅配置了一个`threadPoolKey`= `failfast`，
        并且希望使用`failfast`线程池配置的参数，而`failfast`的线程参数信息配置在`world`业务中，如设置了`coreSize=4`等一系列参数。如果客户端先调用`hello`，
        那么将忽略`failfast`线程的参数信息，直接以默认的参数进行线程初始化，仅仅设置线程名为`failfast`。当客户端调用`world`业务时，发现已经存在`failfast`线程池，
        则直接使用当前线程池，将忽略自己创建的线程参数(为了防止此类问题，最好将线程池配置在配置文件中)
      + 线程池名称生产规则
        1. 如果有设置`threadPoolKey`，则线程组名称为`threadPoolKey`
        2. 如果线程有设置`groupKey`，则线程组名称为`groupKey`
        3. 以上都未设置则线程池名称为：`hystrix-className-number`
      + `coreSize`：核心线程数，默认`10`个
      + `maximumSize`：最大线程数，默认`10`，与核心线程数保持一致，保证是固定线程池(注意，此参数默认是不生效的，需要开启`allowMaximumSizeToDivergeFromCoreSize`) 
      + `maxQueueSize`：默认`-1`，表示阻塞队列为`SynchronizedQueue`，即队列为空，所有请求都转交给线程处理
      + `queueSizeRejectionThreshold`：因为`maxQueueSize`不可以动态调整，所以增加了这个参数，如果`maxQueueSize`未达到阙值，而这个参数达到了阙值，也会开始拒绝请求。
         也就是说，`maxQueueSize`和`queueSizeRejectionThreshold`，那个值小就会以哪个值为标准，如果`maxQueueSize=-1`，那么这个参数也无效，默认`5`
      + `keepAliveTimeMinutes`：线程空闲多少时间后进行回收(注意！需要开启`allowMaximumSizeToDivergeFromCoreSize`才生效)
          如果`coreSize<maximumSize`，则超过这个时间则回收线程`>coreSize`的空闲线程，默认`1`分钟
      + `allowMaximumSizeToDivergeFromCoreSize`：是否允许设置`maximumSize`大小，默认`false`

#### hystrix dashboard
  + [demo传送门](http://blog.csdn.net/u012702547/article/details/78224483)
  + 应用层添加`@EnableHystrixDashboard，@EnableTurbine`即开启监控功能
  + 按照如下配置即可
    
        turbine:
          aggregator:
            cluster-config: SPRING-CLOUD-TUTORIAL, SPRING-CLOUD-TUTORIAL-PROVIDER // 需要监控的应用名称，必须大写，多个则以逗号隔开
          appConfig: SPRING-CLOUD-TUTORIAL,SPRING-CLOUD-TUTORIAL-PROVIDER // 名称必须与上面的一致
          instanceUrlSuffix: actuator/hystrix.stream // 默认使用hystrix.stream访问被监控的应用，但是2.x版本的路径改了，所以这里需要修改

#### hystrix使用demo

        /**
         * 自定义一个builder，因为目前是没有看到可以使用配置的方式让我设置内容
         * 如果没有定义hystrix builder，那么需要在yml文件中配置feign.hystrix.enabled=true
         * 直接使用@EnableHystrix注解仅开启了@HystrixCommand熔断功能，并未开启feign调用的熔断功能
         * @return
         */
        @Bean
        Feign.Builder myHystrixFeignBuilder() {
            HystrixFeign.Builder builder = HystrixFeign.builder();
            // ribbon的超时时间为1s
            builder.options(new Request.Options(1000, 5000));
            // 定义一个全局的group，客户端可以通过HystrixCommand.groupKey指定当前配置
            com.netflix.hystrix.HystrixCommand.Setter setter = com.netflix.hystrix.HystrixCommand.Setter.withGroupKey(
                    HystrixCommandGroupKey.Factory.asKey("test"));
            // hystrix的超时时间为5s
            setter.andCommandPropertiesDefaults(HystrixCommandProperties.Setter().withExecutionTimeoutInMilliseconds(5000));
            builder.setterFactory((t,m)->setter);
            return builder;
        }
    
        @Autowired
        private ProviderCall providerCall;
    
        @GetMapping("/hello")
       // @HystrixCommand(fallbackMethod = "fallback")
        public String provider() {
            return "Hello world provider backup and " + providerCall.getHelloWorld();
        }
    
        @FeignClient(value = "spring-cloud-tutorial-provider-backup")
        //@FeignClient(value = "spring-cloud-tutorial-provider-backup", fallback = ProviderCallFallback.class)
        //@FeignClient(value = "spring-cloud-tutorial-provider-backup", fallbackFactory = ProviderCallFallbackFactory.class)
        interface ProviderCall {
            @RequestMapping(method = RequestMethod.GET, value = "/provider/backup/hello")
            String getHelloWorld();
        }
    
        public String fallback() {
            return "server request fallback";
        }
    
        @Component
        class ProviderCallFallback implements ProviderCall {
            @Override
            public String getHelloWorld() {
                return "feign client fallback";
            }
        }
    
        @Component
        class ProviderCallFallbackFactory implements FallbackFactory<ProviderCall> {
            @Override
            public ProviderCall create(Throwable throwable) {
                return ()->"factory fallback and ex is :"+throwable.getMessage();
            }
        }