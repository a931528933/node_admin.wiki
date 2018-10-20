# 目录和文件
* 目录使用小写+下划线
* 类库、模块文件统一以.js为后缀
* 目录使用小写+下划线
* 模块文件采用驼峰法命名（首字母大写），其它文件采用小写+下划线命名
# 函数和对象、属性命名
* 类的命名采用驼峰法（首字母大写），例如 `User`、`UserType`，默认不需要添加后缀，例如`UserController`应该直接命名为`User`
* 函数的命名使用小写字母和下划线（小写字母开头）的方式，例如 `get_client_ip`
* 方法的命名使用驼峰法（首字母小写），例如 `getUserName`
* 属性的命名使用驼峰法（首字母小写），例如 `tableName`、`instance`
# 常量和配置
* 常量以大写字母和下划线命名，例如 `APP_PATH`和 `NODE_PATH`
* 配置参数以小写字母和下划线命名，例如 `url_header` 和`url_domain`
# 数据表和字段
* 数据表和字段采用小写加下划线方式命名，并注意字段名不要以下划线开头，例如 think_user 表和 user_name字段，不建议使用驼峰和中文作为数据表字段命名。
* 本系统数据库模块基于 MongoDB 设计 ， 在 model 层 数据表名 如 `apples` ， js文件里应为 `apple`
例如 
```javascript
model = Db.main.model('area', AreaSchema);
```
对应数据表里面 就应该是 `areas` 数据表