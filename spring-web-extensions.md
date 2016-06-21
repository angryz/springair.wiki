## HttpMessageConverter 扩展

### 将 "application/x-www-form-urlencoded" 类型的请求转换为对象实例

具体实现：`info.noconfuse.modules.web.http.FormObjectHttpMessageConverter`

使用方法：配置 Spring DispatcherServlet 对应的配置文件，添加如下配置
```xml
<mvc:annotation-driven>
  <mvc:message-converters register-defaults="true">
    <bean class="info.noconfuse.modules.web.http.FormObjectHttpMessageConverter" />
  </mvc:message-converters>
</mvc:annotation-driven>
```