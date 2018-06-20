## 功能需求建模
### 用例图
![](https://github.com/w86827965/Team-Work/blob/master/task4/功能需求静态.png)

### 流程图
![](https://github.com/w86827965/Team-Work/blob/master/task4/功能需求流程图.png)
* 用户登陆后显示相关个人信息；
* 登陆后根据目录进行进入或创建贴吧的操作；（贴吧内容存入相应数据库）
* 进入贴吧后，进行管理帖子以及浏览等操作；（帖子内容存于相应数据库）

## 内容建模
### 类图
![](https://github.com/w86827965/Team-Work/blob/master/task4/内容静态建模.png)
* User类含有用户昵称、ID和密码，可以登录、注册和退出
* Follow类含有用户ID和贴吧ID，可以添加和删除
* Tieba类含有贴吧名称和ID，可以添加、删除、访问和编辑
* Tiezi类含有帖子名称、ID和最后发帖日期，可以添加、删除、访问和编辑
* Ceng类含有层的楼层数、层主昵称、发帖日期和帖子内容，可以添加、删除、访问和编辑


## 超文本建模
### 超文本静态
![](https://github.com/w86827965/Team-Work/blob/master/task4/超文本静态.png)
* 超文本结构模型

### 超文本动态
![](https://github.com/w86827965/Team-Work/blob/master/task4/uwe超文本访问模型.png)
* UWE超文本访问模型

### Web模型
![](https://github.com/w86827965/Team-Work/blob/master/task4/超文本动态.png)

## 适应性建模
### 页面的动态适应
![](https://github.com/w86827965/Team-Work/blob/master/task4/适应性动态建模.PNG)
* Input和register代表登录和注册页面
* Username和Tieba name代表登录成功后显示自己的用户名和关注的贴吧名
* Teiba square页面显示所有的贴吧
* Tieba title和Tieba content表示发帖的标题和发帖内容页面
* Create new tieba表示创建一个新贴吧
* 最后的Tieba content表示浏览贴吧内容的页面