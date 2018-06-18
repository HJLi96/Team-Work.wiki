## Task 5 WEB应用架构设计

### 架构模式：Struts-Spring-Hibernate框架

采用了三层架构：

封装和用户或者其他系统交互

应用或逻辑层：组成业务逻辑

数据层：封装持久存储

Struts是基于MVC风格的，Hibernate框架处理数据访问部分

如图：

![](https://github.com/w86827965/Team-Work/blob/master/Task5/图片1.png)

### MVC
* 网页设计可分为结构层(HTML)、表示层(CSS)、行为层(Javascript)，采用了MVC三层架构，如下：

 View：只管页面的显示和样式展示

 Control：进行页面节点事件的注册和控制，以及页面加载性能的实现。

  Model：真正的逻辑处理，例如jslib库中的form、popup、drag等功能组件都属于model模块。


* view层：
实现了登陆注册和浏览页面。实现了login，admin_*，search等，admin_*也就是往html模版发送变量，管理贴吧的内容，包括浏览，发帖，创建贴吧。 login展示登录和注册部分的视图，search展示搜素部分的视图。
* controller层：
应用程序中处理用户交互的部分，控制器负责从视图读取数据，控制用户输入，并向模型发送数据
* model层：
应用程序中用于处理应用程序数据逻辑的部分，进行数据连接，操作，等等
* 数据库
tiezi_info表：贴子id，贴子标题，最后发帖时间
tiezi_content表（表的名称为贴子id）：楼层，用户名，发帖时间，内容
每当有人回复，插入tiezi_content表时更新tiezi_info表的最后发帖时间
每当有人发帖，插入tiezi_info表（贴子id的值为该表中最后一条记录的贴子值加一），新建一个tiezi_content表
user_join表：用户id，贴吧名称

