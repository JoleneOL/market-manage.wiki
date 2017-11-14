# 测试平台
为了让测试迅速跟进，以及拥有一个效果尚可的演示系统，我们部署了测试平台。
## 数据临时性
平台数据就在任意情况下被清空重置。
## 其他区别
测试平台具备特殊的自动付款功能，在使用主支付（拉卡拉）方式下单之后将有50%可能自动完成付款。
## 入口
管理入口: http://test.lmjia.cn

公众号入口: ![二维码](http://cdn.lmjia.cn/lmjia_test2_wechat_qrcode.jpg)

才才测试平台

## 默认身份
* 最高管理员 root 密码:654321
* 默认代理商 master 密码:123456

## 自动部署
### 环境要求
* maven 3 or +
* java 8 or +
### 激活profile
当前maven配置中允许在执行install时自动部署至测试平台，只要激活了_cj_approved_deploy profile;
激活有2种方式:
1. 设置环境变量_cj_approved_deploy to 1; 各个OS设置方法并不相同，此处不再赘述；
1. 启动install时附加参数 **-P _cj_approved_deploy**
### 执行！
> mvn install -DskipTests=true

执行时会提示输入密码(用户名为执行时用户名，如果开启了openSSH并且信任了你发布的公钥则不再需要密码)；
若需要支持测试平台部署的用户，请跟我(CJ)索取。
### 数据表的变动
测试平台是不会以后也不会支持数据表结构的自动调整；若切换在不同数据表规格之间的版本，建议在 install 完成之后登录服务器执行
> cd /home/deve/

> ./reload.sh
