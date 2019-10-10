```
<dependency>
    <groupId>com.github.ulisesbocchio</groupId>
    <artifactId>jasypt-spring-boot-starter</artifactId>
    <version>2.0.0</version>
</dependency>
```


```
    public static void main(String[] args) {
        BasicTextEncryptor textEncryptor = new BasicTextEncryptor();
        //加密所需的salt(盐)
        textEncryptor.setPassword("password");
        //要加密的数据（数据库的用户名或密码）
        String username = textEncryptor.encrypt("root");
        String password = textEncryptor.encrypt("root123");
        System.out.println("username:"+username); --生成加密后的密文  （每次生成的都是不同的 但解密出来的是一样的）
        System.out.println("password:"+password);
    }
```

```
jasypt.encryptor.password=password
spring.datasource.username=ENC(上一步中得到的密文)
```

```

    @Value("${spring.datasource.username}")
    private String testVar;  --这样得到的就是root
```



如果不想把盐值放在code里面可以 java -jar -Djasypt.encryptor.password=xxxx jarname.jar
