# 两种方式：
## 1，将配置文件直接用@PropertySource("classpath:stuff.properties")来引入配置文件，用@value("${key}")来取用值

## 2，将配置文件与pojo类来绑定，然后外部直接引用这个pojo类
##    @Configuration
##    @PropertySource("classpath:stuff.properties")
##    @ConfigurationProperties(prefix="com.stuff")
## 可以用`@Autowired`来进行取用