ElaraWeb云渲染平台分为两个部分，一个是基于web端的渲染节点管理的服务器(node_manager_build压缩包里面)，另外一个是渲染服务器(render_server压缩包里面)

- ### 部署基于Nodejs的云渲染web平台

- 1.安装必要的运行环境

```
1.Git win x64
2.mongodb win x64
3.node (http://www.nodejs.org/)

安装完之后都需要将git的bin目录和mongodb的bin目录加入到windows的环境变量里面
```

- 2.解压ElaraWeb(node_manager_build)的包

解压后用控制台进入`NodeManager`目录，然后依次执行下面命令：

```
npm install --registry https://registry.npm.taobao.org
npm install -g bower --registry https://registry.npm.taobao.org
cd public
bower install
```

接着新建一个用来存储mongodb的文件目录，比如 d:\elaraweb_data，打开控制台，输入:

```
mongod --dbpath=D:\elaraweb_data (必须有这个目录，不然会出错)
```
下一步写入登陆账号信息，保留这个控制台窗口，再新建一个控制台窗口，输入:

```
mongo
use User
db.createCollection("admins")
db.admins.insert({userid: "test", password: "123456"})
```


- 3.设置渲染服务器ip/域名

打开`NodeManager`目录下的`render_machine_config.js`文件，将`render_server_ip_list`列表里面的ip/域名换成当前渲染服务器的ip/域名


- 4.启动Web

先设置`node_manager_on_cloud_start.bat`脚本里面`--dbpath`指向的目录，就是上面设置的Mongodb存储数据的目录

然后运行`node_manager_on_cloud_start.bat`批处理文件就可以成功启动服务器了。


- ### 部署RenderServer
- 1.解压RenderServer压缩包，修改`start_server.bat`文件里面的node启动参数`renderserver2.rendease.com`为部署的web的ip/域名

- 2.修改`bin`目录下的`manager.ini`的目录都变更为当前系统的目录。

- 3.点击`start_server.bat`启动服务器。


- ### 常见问题

- 1.启动服务器失败，缺少MSVCP DLL文件

解决方法：下载Visual C++ Redistributable 2015 安装(https://www.microsoft.com/en-us/download/details.aspx?id=48145)

- 2.提交不了文件

解决方法: 因为证书不被浏览器信任的原因，所以需要用浏览器访问下 https://(渲染服务器地址):4000，信任下。浏览器推荐用Chrome
