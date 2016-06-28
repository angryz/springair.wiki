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