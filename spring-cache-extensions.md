## 基于 Memcached 的缓存工具扩展

#### 外部依赖

```groovy
dependencies {
    compile 'com.googlecode.xmemcached:xmemcached:2.0.+'
}
```

#### 使用方法

添加 Spring 配置，其中 `memcachedClientBuilder` 请根据自己的情况进行配置，

```xml
<cache:annotation-driven cache-manager="memcachedCacheManager"/>
<context:component-scan base-package="your.package.needs.caching"/>

<bean id="memcachedClientBuilder" class="net.rubyeye.xmemcached.XMemcachedClientBuilder">
    <constructor-arg type="java.lang.String" value="192.168.99.100:11211"/>
    <property name="commandFactory">
        <bean class="net.rubyeye.xmemcached.command.BinaryCommandFactory"/>
    </property>
</bean>

<bean id="memcachedCacheManager" class="info.noconfuse.modules.cache.support.MemcachedCacheManager">
    <property name="memcachedClientBuilder" ref="memcachedClientBuilder"/>
    <property name="cacheNames">
        <set>
            <value>foobar</value>
            <value>hello</value>
        </set>
    </property>
</bean>
```

之后就正常使用 Spring Cache 框架的 `@Cacheable` `@Caching` `@CachePut` `@CacheEvict` 等注解即可，具体请参考 [Caching Data with Spring](https://spring.io/guides/gs/caching/) 及 [Spring Framework Reference: Cache](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/cache.html)