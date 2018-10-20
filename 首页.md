# Node_admin 后台使用

## 快速开始 Getting Start

***
### 步骤①  克隆项目到仓库
```git
git clone git://github.com/a931528933/node_admin.git
```
### 步骤②  终端中使用 npm install安装所需依赖
```npm
npm install
```
### 步骤③ 终端中运行 node app.js
```npm
node app.js
```
### 步骤④ 使用pm2 守护托管工具部署应用
#### 安装PM2
```npm
npm install pm2 -g
```
#### 启动守护
```npm
pm2 start app.js -max [max 最大线程 n n个线程 ]
```


