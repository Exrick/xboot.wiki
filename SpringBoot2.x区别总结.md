> 此处仅总结该项目中使用到的区别 详见[官方变动文档](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.0-Migration-Guide) `原` 指Spring Boot版本<=1.5.10.Release `新` 指 Spring Boot版本>=2.0.0.Release

### JPA相关
原：

~~T findOne(ID var1);~~

新：
```java
Optional<T> findById(ID var1);
```

原：

~~void delete(ID var1);~~

新：
```java
void deleteById(ID var1);
```
### 配置文件相关
- context-path

    原：

    ~~server.context-path~~

    新：

    ```properties
    server.servlet.context-path
    ```
- Spring Security

    原：
    
    ~~security.*~~

    新：

    [见Security变动官方文档](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-Security-2.0)
- 文件上传：

    原：

    ~~spring.http.multipart.maxFileSize~~

    ~~spring.http.multipart.maxRequestSize~~

    新：
    ```properties
    spring.servlet.multipart.maxFileSize
    spring.servlet.multipart.maxRequestSize
    ```

### 更多详见[官方变动文档](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.0-Migration-Guide)