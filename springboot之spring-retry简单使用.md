```
		<dependency>
			<groupId>org.springframework.retry</groupId>
			<artifactId>spring-retry</artifactId>
			<version>1.1.2.RELEASE</version>
		</dependency>
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjweaver</artifactId>
			<version>1.5.4</version>
		</dependency>
```
 2. 启动类添加@EnableRetry注解

```
@Service
public class RemoteService {
 
    private static final Logger logger = LoggerFactory.getLogger(TestController.class);
     /**
     * @Retryable
     * value: 指定发送的异常进行重试，如果未抛出指定异常，则不重试
     * include: 和 value 一样，默认为空，当 exclude 也为空时，所有异常都重试
     * exclude: 指定异常不重试
     * maxAttemps: 重试次数，默认为3
     * backoff: 重试补偿机制，默认没有
     *
     * @Backoff
     * delay: 指定延迟时间，单位毫秒
     * multiplier: 指定延迟的倍数，比如 delay = 1000, multiplier = 2 时，
     * 第一次重试为 1 秒，第二次重试为 2 秒，第三次重试为 4 秒
     *
     */
    @Retryable(value= {BusinessException.class},maxAttempts = 3,backoff = @Backoff(delay = 5000l,multiplier = 2))
    public void call() throws Exception {
        logger.info(LocalDateTime.now() + " do something...");
        throw new BusinessException("RPC调用异常");
    }
    @Recover
    public void recover(BusinessException e) {
        logger.info(" ---------------------------  "); //@Recover 用于@Retryable重试失败后处理方法，此注解注释的方法参数一定要是@Retryable抛出的异常，否则无法识别，可以在该方法中进行日志处理。
        logger.info(e.getMessage());
    }
}
```

how to invoke

```
@RestController
@RequestMapping("/test")
public class TestController {
 
    private static final Logger logger = LoggerFactory.getLogger(TestController.class);
 
    @Autowired
    private RemoteService remoteService;
 
    @RequestMapping("/test")
    public String login() throws Exception {
        remoteService.call();  ---如果是这个样不是异步的 只有等重试完成后才返回结果
        return String.valueOf("11");
    }
```



实际测试如果maxAttempts = 3, backoff = @Backoff(delay = 4000, multiplier = 3)  输出的log信息为
```
INFO http-nio-8888-exec-1 2019-10-09 12:32:40  - 2019-10-09T12:32:40.849 do something...
INFO http-nio-8888-exec-1 2019-10-09 12:32:44  - 2019-10-09T12:32:44.849 do something...
INFO http-nio-8888-exec-1 2019-10-09 12:32:56  - 2019-10-09T12:32:56.849 do something...
INFO http-nio-8888-exec-1 2019-10-09 12:32:56  - RPC调用异常

重试最高次数为3次 从第一次调用就算所以时间间隔为 4s，12s(4*3)

```
