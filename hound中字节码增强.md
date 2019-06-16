* 使用基于 [ByteBuddy](https://notes.diguage.com/byte-buddy-tutorial/) 字节码修改框架
* 增强原理
  * 在spring中我们定义一个aop，大概会需要目标对象，切入点，通知等。而在hound中差不多一样也是这样的原理，目标对象，切入方法，切入以后的操作
  * TODO

* 以tomcat插件为例，解析如何增强一个目标点
    * 【1】: 标示当前插件的名称(TODO)
    * 【2】：切入的目标对象，即需要对哪个类进行增强操作 `named` 是`ByteBuddy`方法语法
    * 【3】：切入目标方法(根据插件会定义三种),示例中第一个参数`ByteBuddy`中语法,该示例中第二个参数即为当前增强操作（aop中的通知），具体可以参看 [插件](#https://github.com/bytes1024/hound/wiki/hound%E4%B8%AD%E7%9A%84%E6%8F%92%E4%BB%B6) 部分
    * 【4】：切入以后的操作
  ```
   public class Tomcat7xPlugin extends AbstractPluginDefine {
        @Override
        public void init(AbstractPluginDefine.PluginDefineBuilder defineBuilder) {
            //【1】
            defineBuilder.pointName("tomcat")
                //【2】
                .pointClass(named("org.apache.catalina.core.StandardHostValve"))
                //【3】
                .pointMethod(named("invoke")
                                .and(takesArguments(2))
                                .and(takesArgument(0, named("org.apache.catalina.connector.Request")))
                                .and(takesArgument(1, named("org.apache.catalina.connector.Response")))
                         //【4】
                        , TomcatMethodInterceptor.class);

        }
  }