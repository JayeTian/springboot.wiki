## spring boot 入门

- **概述**

  Spring Boot是由Pivotal团队提供的全新框架，其设计目的是用来简化新Spring应用的初始搭建以及开发过程。该框架使用了特定的方式来进行配置，从而使开发人员不再需要定义样板化的配置。

  Spring Boot最大的亮点就是它的自动化配置，只需要简单的几句配置代码就可以整合一个框架

  > 详情可参考：https://docs.spring.io/spring-boot/docs/2.0.2.RELEASE/reference/htmlsingle

- **常用注解**

  - @Configuration

  > 它是被spring boot 推崇的。
  >
  > 从Spring3.0，@Configuration用于定义配置类，可替换xml配置文件，被注解的类内部包含有一个或多个被@Bean注解的方法，这些方法将会被AnnotationConfigApplicationContext或AnnotationConfigWebApplicationContext类进行扫描，并用于构建bean定义，初始化Spring容器。

  ```java
  @Configuration
  public class TestConfig {
  
      @Bean
      public String getString() {
          return "Jaye";
      }
  
  }
  ```

- **配置文件**

  spring boot 默认加载 application.properties /application.yml 配置文件，它们可以同时存在，也可以只存在一个。同时存在时它们时互补的关系。我们只需在这两个配置文件中简单配置就可以是使用spring boot 为我们集成的开发框架

  - yml语法

    > yml可以使配置文件具有结构化,语法比较简单直接看例子即可

    ```yaml
    #相当与 .properties 中的  server.port=8000
    #注意，冒号与值之间必须有空格
    server:
      port: 8000
    
    #maps  Map数据类型
    #list  List数据类型
    #car   对象数类型
    #${person.name}  获取已有的值，可以和字符串直接拼接
    #${random.long(500000)} 获取一个随机数
    person:
      first-name: 田
      name: 杰熠
      age: 28
      birth: 1991/10/17
      boss: true
      maps: {one: 张三, two: 李四}
      list: [王五,孙六]
      car:
        name: ${person.name}_凯迪拉克
        price: ${random.long(500000)}
    ```

  - @ConfigurationProperties读取配置文件

    > @ConfigurationProperties批量的读取配置文件，可以将配置文件直接映射为一个类
    >
    > 可以自动匹配  - 与驼峰 格式转换，支持复杂类型

    ```java
    //prefix  配置文件的前缀
    @Component
    @ConfigurationProperties(prefix = "person")
    public class Person {
    
        private String firstName;
    
        private String name;
    
        private int age;
    
        private boolean boss;
    
        private Date birth;
    
        private Map<String, String> maps;
    
        private List<String> list;
    
        private Car car;
        
        .......
    }
    ```

    

  - @Value读取配置文件

    > @Value读取配置文件中的一个值，为字段赋值
    >
    > 不支持  - 与 驼峰 格式转换，不支持复杂类型

    ```java
    @Component
    public class Person1 {
    
        @Value("${person.first-name}")
        private String firstName;
    
        @Value("${person.name}")
        private String name;
    
        @Value("${person.age}")
        private int age;
    
        @Value("${person.boss}")
        private boolean boss;
    
        @Value("${person.birth}")
        private Date birth;
    
        /*@Value("${person.maps}")*/   //不支持复杂数据类型
        private Map<String, String> maps;
    
       /* @Value("${person.list}")*/
        private List<String> list;
    
        /*@Value("${person.car}")*/
        private Car car;
        
        .....
    }
    ```

  - 使用Environment方式

    > 不支持复杂类型

    ```java
    @Test
    public void EnvironmentTest() {
    
        String s = env.getProperty("person.first-name");
        Assert.assertEquals(s, "田");
    
        String property = env.getProperty("person.name");
        Assert.assertEquals(property, "杰熠");
    
        Integer integer = env.getProperty("person.age", Integer.class);
        Assert.assertTrue(integer == 28);
    
        Date date = env.getProperty("person.birth", Date.class);
        Assert.assertNotNull(date);
    
        Boolean aBoolean = env.getProperty("person.boss", Boolean.class);
        Assert.assertTrue(aBoolean);
    
        Map<String, Object> map = env.getProperty("person.maps", Map.class);
        Assert.assertNull(map);
    
        List list = env.getProperty("person.list", List.class);
        Assert.assertNull(list);
    
        Car car = env.getProperty("person.car", Car.class);
        Assert.assertNull(car);
        
        //获取当前活跃的配置
        String[] activeProfiles = env.getActiveProfiles();
        Assert.assertEquals(activeProfiles[0], "dev");
    
        //获取当前默认的配置
        String[] defaultProfiles = env.getDefaultProfiles();
        Assert.assertEquals(defaultProfiles[0], "default");
    }
    ```

    

  - @PropertySource读取自定义配置文件

    > 除了application.properties /application.yml 默认的核心配置文件外，如何读取其他自定义配置文件呢？需要使用@PropertySource注解先加载自定义的配置文件
    >
    > **经测试@PropertySource 暂不支持.yml结尾的命名的配置文件**

    ```java
    @Component
    @PropertySource(value = {"classpath:person.properties"})
    public class Person2 {
    
        private String firstName;
    
        @Value("${person1.name}")
        private String name;
        
        private int age;
    
        private boolean boss;
    
        private Date birth;
    
        private Map<String, String> maps;
    
        private List<String> list;
    
        private Car car;
        
        ......
    }
    ```
    > 定义  person.properties

    ```properties
    person1.name=沛溪
    ```

    

  - 自动提示

    > spring boot 集成的配置在 配置文件中编写时有自动提示信息，那么自己编写的类在编写配置文件时如何也能有自动提示呢？

    1. 添加相关依赖包

       ```xml
       <dependency>
           <groupId>org.springframework.boot</groupId>
           <artifactId>spring-boot-configuration-processor</artifactId>
           <scope>provided</scope>
       </dependency>
       ```

    2. 自定义类上要配置 @ConfigurationProperties 注解

       ```java
       @Component
       @ConfigurationProperties(prefix = "person")
       public class Person {
       
           private String firstName;
       
           private String name;
           
           ......
       }
       ```

- **热部署**

  热部署可以使代码修改后不用重启，而自动编译更新

  > **在eclipse中，只要添加依赖，保持文件就可以自动部署。而在IDEA中需要手动的 Ctrl+F9 来完成自动部署。当然也可以在设置中设置成自动模式，具体如何做这里不做具体说明，自行百度即可**

  - 添加相关依赖

    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>
    ```

 

- **日志**

  默认情况下，Spring Boot会用Logback来记录日志，并用INFO级别输出到控制台。在运行应用程序和其他例子时，你应该已经看到很多INFO级别的日志了。Logback是log4j框架的作者开发的新一代日志框架，它效率更高、能够适应诸多的运行环境，同时天然支持SLF4J。

   - 配置日志级别

      > 所有受支持的日志记录系统都可以通过使用TRACE，DEBUG，INFO，WARN，ERROR，FATAL或OFF之一

      ```properties
      logging.level.com.zzrenfeng.mapper=DEBUG
      ```

  - 多彩日志
      ```properties
      spring.output.ansi.enabled=ALWAYS
      ```

      > 1. NEVER：禁用ANSI-colored输出（默认项）
      > 2. DETECT：会检查终端是否支持ANSI，是的话就采用彩色输出（推荐项）
      > 3. ALWAYS：总是使用ANSI-colored格式输出，若终端不支持的时候，会有很多干扰信息，不推荐使用 
      > 4. **但经测试只有设置为 ALWAYS 时才会起作用**

  

-  **事务管理**

    Spring Boot 使用事务非常简单，首先使用注解 @EnableTransactionManagement 开启事务支持后，
    然后在需要事务的方法上添加注解 @Transactional 便可。

    > 注意 : 
    >
    >  ​mysql数据库 MyISAM引擎 不支持事物管理,事务型数据库的首选引擎 InnoDB 
    >
    > Spring Boot 项目在测试类中使用@Transactional,无论是否有异常，都会自动回滚

      -   **开启事物**
          ```java
          //在项目启动类中,添加@EnableTransactionManagement注解
          @SpringBootApplication
          @EnableTransactionManagement
          public class Application {
              public static void main(String[] args) {
                  SpringApplication.run(Application.class, args);
              }
          }
          ```

    - **使用事物**

      ```java
      /**
      * 示例中 
      * 使用insertUser添加数据没有异常发生可以添加成功
      * 使用insertUser1添加数据因方法中发生异常，数据不会被添加成功
      */
      @Test
      public void transactionalTest(){
          UserDo userDo = new UserDo();
          userDo.setId("1");
          userDo.setName("Jaye");
          userService.insertUser1(userDo);
          //  userService.insertUser(userDo);
      }
      ```
      ```java
      @Service
      public class UserService {

          @Resource
          private UserMapper userMapper;

          @Transactional
          public void insertUser(UserDo userDo) {
              userMapper.insertUser(userDo);
          }

          @Transactional
          public void insertUser1(UserDo userDo) {
              userMapper.insertUser(userDo);
              int i = 1 / 0;
          }

      }
      ```

- **参数验证**

     开发web项目有时候我们需要对controller层传过来的参数进行一些基本的校验，比如非空，非null，整数值的范围，字符串的个数，日期，邮箱等等。最常见的就是我们直接写代码校验，这样以后比较繁琐，而且不够灵活。在Spring Boot项目自带了Hibernate validator 5 (http://hibernate.org/validator/) 实现，所以我们可以非常方便的使用这个特性 。

    -  **在实体类中的使用**


      ```java
       /**
       * 
       * 
       * @author 田杰熠
       */
      public class SysUser {


        /**
         * 主键
         */
        private java.lang.String id;
        /**
         * 账号
         */
          @NotNull(message = "账号不能为空")
          @Size(min=3, max=16, message = "账号长度必须在3和16之间")
        private java.lang.String userCode;
        /**
         * 用户昵称
         */
        private java.lang.String nickname;
        /**
         * 密码
         */
        private java.lang.String password;
    
      }
      ```


     -  **Controller层**

      ```java
      //实体类注解校验使用@Validated
      @RequestMapping("/add")
      public void save(@Validated SysUser user) {
        sysUserService.insert(user);
      }
      ```

     - **Controller层,基本参数验证**

      在Controller层很多情况都是以基本类型参数进行传递,那么该如何进行参数验证呢,在spring boot 中也很简单,只需两步就可完成
      1. 在类名上添加@Validated注解
      2. 在参数前直接使用注解 
  ```java
  @Validated
  @RestController
  public class UserController extends BaseController{
  
      @Resource
      private SysUserService sysUserService;
  
  
      @ResponseBody
      @RequestMapping("/getUser")
      public SysUser getUser(@Size(min=1,max=3,message="参数的长度必须在1到3位之间") 			 @RequestParam String id) {
          SysUser user = sysUserService.findByKey(id);
          return user;
      }
  ```

  * **在页面中显示错误信息**

  1. 修改controller
  ```java
  @RequestMapping("/updateUser")
  public String updateUser(@Validated @ModelAttribute(value="user") SysUser user,BindingResult bindingResult){
      if(bindingResult.hasErrors()){
          return "editUser";
      }
      sysUserService.updateByKeySelective(user);
      return "";
  } 
  ```
  > - 在验证的实体类后面添加BindingResult 接受参数错误信息
  > -  if(bindingResult.hasErrors()) 如何有错误信息返回编辑用户信息页面


  1. 页面编写
  ```html
  //这里以thymeleaf举例, 如果使用的是 jsp,freemarker自行百度
  <!DOCTYPE html>
  <html xmlns:th="http://www.thymeleaf.org/">
  <head>
  <meta charset="UTF-8">
  <title>Insert title here</title>
  </head>
  <body>
        <form th:action="@{/updateUser}" th:method="post" th:object="${user}">
           <input type="hidden"  th:field="*{id}">
           <input type="text"    th:field="*{userCode}">
           <p th:if="${#fields.hasErrors('userCode')}" th:errors="*{userCode}"></p><br>
           <input type="text"    th:field="*{nickname}" ><br>
           <input type="submit" value="提交">
        </form>
  </body>
  </html>
  ```

  


  *  **校验常用的注解如下：**

  ```
  空检查
      @Null       验证对象是否为null
      @NotNull    验证对象是否不为null, 无法查检长度为0的字符串
      @NotBlank 检查约束字符串是不是Null还有被Trim的长度是否大于0,只对字符串,且会去掉前后空格.
      @NotEmpty 检查约束元素是否为NULL或者是EMPTY.
  
  Booelan检查
      @AssertTrue     验证 Boolean 对象是否为 true  
      @AssertFalse    验证 Boolean 对象是否为 false  
  
   
  
  长度检查
      @Size(min=, max=) 验证对象（Array,Collection,Map,String）长度是否在给定的范围之内  
      @Length(min=, max=) 验证字符串长度是否包含在最小值和最大值之间。
  
  
  日期检查
      @Past       验证 Date 和 Calendar 对象是否在当前时间之前  
      @Future     验证 Date 和 Calendar 对象是否在当前时间之后  
      @Pattern    验证 String 对象是否符合正则表达式的规则
  
   
  
  数值检查，建议使用在Stirng,Integer类型，不建议使用在int类型上，因为表单值为“”时无法转换为int，但可以转换为Stirng为"",Integer为null
  
      @Min            验证 Number 和 String 对象是否大等于指定的值  
      @Max            验证 Number 和 String 对象是否小等于指定的值  
  
  @DecimalMax 被标注的值必须不大于约束中指定的最大值. 这个约束的参数是一个通过BigDecimal定义的最大值的字符串表示.小数存在精度
  
  @DecimalMin 被标注的值必须不小于约束中指定的最小值. 这个约束的参数是一个通过BigDecimal定义的最小值的字符串表示.小数存在精度
  
  @Digits     验证 Number 和 String 的构成是否合法  
  @Digits(integer=,fraction=) 验证字符串是否是符合指定格式的数字，interger指定整数精度，fraction指定小数精度。
  
  
  @Range(min=, max=) 检查数字是否介于min和max之间.
      @Range(min=10000,max=50000,message="range.bean.wage")
      private BigDecimal wage;
  
  @CreditCardNumber信用卡验证
  @Email  验证是否是邮件地址，如果为null,不进行验证，算通过验证。
  ```

-  **统一异常处理**

   我们在做Web应用的时候，请求处理过程中发生错误是非常常见的情况。Spring Boot提供了一个默认的映射：/error，当处理中抛出异常之后，会转到该请求中处理，并且该请求有一个全局的错误页面用来展示异常内容。如下:

   ![1547013318540](C:\Users\ADMINI~1\AppData\Local\Temp\1547013318540.png)

   虽然，Spring Boot中实现了默认的error映射，但是在实际应用中，上面你的错误页面对用户来说并不够友好，我们通常需要去实现我们自己的异常提示。


  * **编写自定义异常-信息类**

  ```java
  /**
   * 自定义异常-信息类
   * @author 田杰熠
   *
   */
  public class MyException extends RuntimeException{
  
  	private static final long serialVersionUID = 1L;
  	
      private String msg;
  
  	public String getMsg() {
  		return msg;
  	}
  	public void setMsg(String msg) {
  		this.msg = msg;
  	}
  	
  	public MyException(String msg) {
  		super();
  		this.msg = msg;
  	}
  	
  }     
  ```

  * **编写统一异常处理类**

  ```java
  /**
   * 统一异常处理类
   * @author 田杰熠
   *
   */
  @ControllerAdvice
  public class GlobalExceptionHandler {
  
  	/**
       * 全局异常捕捉处理
       * @param ex
       * @return
       */
      @ResponseBody
      @ExceptionHandler(value = Exception.class)
      public Map<String, Object> errorHandler(HttpServletRequest req,Exception ex) {
      	Map<String, Object> map = new HashMap<>();
      	map.put("msg", ex.getMessage());
          map.put("url", req.getRequestURL());
          return map;
      }
      
      
      /**
       * 拦截捕捉自定义异常 MyException.class
       * @param ex
       * @return
       */
      @ResponseBody
      @ExceptionHandler(value = MyException.class)
      public Map<String, Object> myErrorHandler(HttpServletRequest req,MyException ex) {
          Map<String, Object> map = new HashMap<>();
          map.put("msg", ex.getMsg());
          map.put("url", req.getRequestURL());
          return map;
      }
  }
  ```
  > @ControllerAdvice定义统一的异常处理类 
  >
  >
  > @ExceptionHandler用来定义函数针对的异常类型
  >
  > 该类是返回JSON格式数据,统一可以以页面的形式返回这里就不在做陈述



-  **单元测试**

  在spring boot 项目中，编写单元测试非常简单，只需要添加依赖和注解就可以使一个成为测试类.

  spring boot的测试类非常强大，对Dao层，Service层 ，Controller 层 都可以进行单元测试。还支持单元测试回滚。

  > 单元测试回滚：在单元测试时如果不想造成脏数据，只需要在方法上加上@Transactional注解

  - 添加依赖

    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    ```

  - 编写测试类

    ```java
    @RunWith(SpringRunner.class)
    @SpringBootTest
    public class SpringBootDemoApplicationTests {
    
        @Resource
        private Person person;
    
        @Test
        public void contextLoads() {
            System.out.printf(person.toString());
        }
        
        
        //单元测试回滚 ，不会真正的去提交数据
        @Test
        @Transactional
        public void transactionalTest(){
            UserDo userDo = new UserDo();
            userDo.setId("5");
            userDo.setName("Jaye5");
            userService.insertUser(userDo);
        }
        
        
    }
    ```