> 这个页面用来显示贴吧云文件结构

## 文件结构
* install 安装界面
* javascripts js文件
* stylesheets css文件
* lib
 * account.php 完成贴吧云账号登录与注册功能,禁止直接访问
 * api.php 自动更新所需接口函数
 * bind.php 百度账号绑定功能,GET传值,可能存在bug
 * config.inc.php 配置文件
 * func.sign.php 签到函数
 * install.php 安装程序,包括配置文件写入、数据库创建等功能
 * updater.php 自动更新程序
 * ver.php 记录版本
* cron.php 计划任务文件
* help.html帮助文件
* index.php 主页
* info.api 自动更新接口,对于使用者这个文件不是必须的
* login.php 登录
* register.php 注册
* updater.log 更新记录文件