<p><h1 align="center">基于SSM+Jsp的房屋租赁系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于 SSM + JSP 的房屋租赁系统，前端采用 Layui，后端按 Controller / Service / Mapper 分层，围绕房源、设备、订单、报修、用户与后台权限展开。用户可浏览房源、查看房屋详情与配套设施、按价格排序、发布和管理自己的房源、预定看房并申请签订租赁合同；管理员通过菜单与角色权限管理房源、订单、报修、用户、菜单、角色和操作日志。

### 访问与账号

- 前端访问地址：http://localhost:8080/index.html
  - 用户：user / 密码：123456
- 后端访问地址：http://localhost:8080/admin/index.html
  - 管理员：admin / 密码：123456

### 技术实现

- 前端：JSP、Layui
- 后端：Spring、SpringMVC、MyBatis
- 核心代码模块：HouseController / HouseDetailController、OrderController、HouseFaultController、UserController、AdminController、MenusController、RolesController、LogController；实体包含 House、HouseEquipment、UserOrder、HouseFault、User、Admin、Roles、Menus、Log。

### 主要功能

#### 用户：

- 基本操作：登录、注册、修改密码、退出
- 房源查看：房源列表、价格排序、房屋详情、配套设施查看
- 房源管理：发布房源、我的发布、房源修改、房源删除
- 租赁流程：预定看房、申请签订合同、我的租房、租房信息修改与删除
- 报修与订单：提交房屋故障、查看我的报修、查看我的订单

#### 管理员：

- 基本操作：登录、修改密码、退出
- 权限管理：菜单树维护、角色管理、角色菜单分配
- 房源管理：房源列表、添加房源、修改房源、删除房源、配套设施维护
- 业务管理：订单列表与状态修改、订单删除、房屋故障列表与状态处理
- 用户与日志：用户列表、用户修改、用户删除、操作日志查询

### 运行提示

- 需先建立 `HouseRentalSystem\src\resources\upload\hrs` 目录用于图片上传，并在 `MyUtil` 中同步修改路径配置。
- 地图相关功能需要配置可用的高德开放平台 Key。

## 环境

- `<b>`IntelliJ IDEA 2021.2 `</b>`
- `<b>`Mysql 5.7.26 `</b>`
- `<b>`Navicat  11.1.20.0 `</b>`
- `<b>`Tomcat 7.0.73 `</b>`
- `<b>`JDK 1.8 `</b>`

## 缩略图

![](screenshot/1.png)
![](screenshot/2.png)
![](screenshot/3.png)
![](screenshot/4.png)
![](screenshot/5.png)
![](screenshot/6.png)
![](screenshot/7.png)
![](screenshot/8.png)
![](screenshot/9.png)
![](screenshot/10.png)
![](screenshot/11.png)
![](screenshot/12.png)
![](screenshot/13.png)
![](screenshot/14.png)
![](screenshot/15.png)
