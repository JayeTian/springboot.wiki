## spring boot的第一个项目

* **maven构建项目**

  ```
  打开eclipse -> 使用 CTRL+N 打开新建页面 -> 搜索 maven -> 选择 maven project  ->  下一步
  注：具体详细构建过程不再陈述,不了解可百度maven项目构建
  ```

* **项目结构介绍**


    ```
    maven 的基础结构共三个文件:  
    
       * src/main/java 程序开发以及主程序入口
       * src/main/resources 配置文件
       * src/test/java 测试程序
    
    spring boot建议的目录结果如下
    
      com
       +- zzrenfeng
        +- demo
         +- Application.java
         |
         +- entity
         |  +- Customer.java
         |  +- CustomerRepository.java
         |
         +- dao
         |	+- CustomerDao.java
         |
         +- service
         |  +- CustomerService.java
         |
         +- controller
         |  +- CustomerController.java
         |
        
        * Application.java 建议放到根目录下面,主要用于做一些框架配置
        * entity 实体层
        * dao 数据库访问层
        * service 层主要是业务类代码
        * controller 负责页面访问控制
    
    ```

* **编制pom.xml**

   ```
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.0.2.RELEASE</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <dependencies>
        <!--web基本包-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
   ```


* **编制Application.java  项目入口**

  ```java
  /*@SpringBootApplication (包括三个注解
      @Configuration：表示将该类作用_springboot配置文件类。
      @EnableAutoConfiguration:表示程序启动时，自动加载_springboot默认的配置。
      @ComponentScan:表示程序启动是，自动扫描当前包及子包下所有类。
  )*/
  @SpringBootApplication
  public class Application {
      public static void main(String[] args) {
          SpringApplication.run(Application.class, args);
      }
  }
  ```

  



* **编制HelloWorldController.java**

  ```java
  @RestController
  public class HelloWorldController {
    
      @RequestMapping("/hello")
      public String index() {
          return "Hello World !";
      }
  }
  ```

  > @RestController 的意思就是controller里面的方法都以json格式输出！

  

* **运行**
       启动 Application.java 在浏览器中输入  http://127.0.0.1:8080/hello 即可
       
* **总结**

    使用spring boot可以非常方便、快速搭建项目，使我们不用关心框架之间的兼容性，适用版本等各种问题，我们想使用任何东西，仅仅添加一个配置就可以，所以使用sping boot非常适合构建微服务。
