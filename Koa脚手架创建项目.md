# Koa脚手架创建项目

2018年12月2日 22:22:22


## 1、全局安装
npm install koa-generator -g
## 2、创建项目
koa koa_cli
## 3、安装依赖
cd koa_cli
npm install
## 4、启动项目
npm start

## 创建完成之后，项目结构如下所示：
![](https://img-blog.csdnimg.cn/20181121093900289.png)
## 在这里插入图片描述
### 项目介绍：
### bin/www为配置文件，入口
### node_modules为所依赖文件
### public为所需静态文件
### routes为路由文件
### view为前端模板文件
### app为中枢文件，内容管理汇总