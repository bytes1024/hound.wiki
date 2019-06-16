* hound中的插件目前包括
  * 增强类型插件
     * hound-plugins-define
  * 数据传输类型插件
     * hound-transfers-define

* 增强类型插件
  * 定义插件
    * 在 `META-INF/plugins` 或者 `META-INF/services`目录下创建 `com.bytes.hound.plugins.define.PluginDefine` 文件
    * `com.bytes.hound.plugins.define.PluginDefine` 文件类容 可以是`key=value` 或者`value`方式
      ```
        plugin-tomcat7x = com.bytes.hound.plugins.tomcat.Tomcat7xPlugin
        或者
        com.bytes.hound.plugins.tomcat.Tomcat7xPlugin 
      ```
  * 增强目标，在下面的示例中【1】【2】标注即为增强的目标,【3】定义了如何增强目标,在hound中他是一组拦截器实现（即aop中的通知，可 [参考hound中的拦截器TODO]()）
    
     ```
      public class Tomcat7xPlugin extends AbstractPluginDefine {
        @Override
        public void init(AbstractPluginDefine.PluginDefineBuilder defineBuilder) {
         
            defineBuilder.pointName("tomcat")
                //【1】
                .pointClass(named("org.apache.catalina.core.StandardHostValve"))
                //【2】
                .pointMethod(named("invoke")
                                .and(takesArguments(2))
                                .and(takesArgument(0, named("org.apache.catalina.connector.Request")))
                                .and(takesArgument(1, named("org.apache.catalina.connector.Response")))
                         //【3】
                        , TomcatMethodInterceptor.class);

          }
      }
     ```