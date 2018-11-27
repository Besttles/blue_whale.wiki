# 两种方式：
## 1，将配置文件直接用@PropertySource("classpath:stuff.properties")来引入配置文件，用@value("${key}")来取用值

## 2，将配置文件与pojo类来绑定，然后外部直接引用这个pojo类
##    @Configuration
##    @PropertySource("classpath:stuff.properties")
##    @ConfigurationProperties(prefix="com.stuff")
## 可以用`@Autowired`来进行取用

## 参数间的互相引用
`com.didispace.blog.name=程序猿DD
com.didispace.blog.title=Spring Boot教程
com.didispace.blog.desc=${com.didispace.blog.name}正在努力写《${com.didispace.blog.title}》`