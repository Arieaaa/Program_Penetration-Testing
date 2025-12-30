# 第五章：安全评估基础

## Juice Shop 安装
`docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop`
![alt text](pics/1.png)

## 配置 BurpSuite
* 配置 BurpSuite，将“拦截”模式设置为关闭，然后浏览站点。这允许 Burp 记录来自服务器的不同请求，这些请求以后可能会有所帮助。
![alt text](pics/2.png)
![alt text](pics/3.png)

## 实验一：对 Juice Shop 进行信息收集
1. 在网页中打开Juice Shop页面
![alt text](pics/4.png)
2. 点击图片，可以看到该站其他用户的评论，通过查看评论可以得到管理员的电子邮件地址为：`admin@juice-sh.op`
![alt text](pics/5.png)
3. 在搜索框中进行搜索后，查看搜索网页地址，可以得到搜索参数
![alt text](pics/6.png)
4. 通过翻找jim评论，可以得到jim谈论的是星际迷航这一电视节目
![alt text](pics/7.png)

## 实验二：对 Juice Shop 进行注入
1. 得到管理员的电子邮件地址为：`admin@juice-sh.op`，在登录界面对其进行sql注入尝试。
![alt text](pics/8.png)
2. 发现注入成功
![alt text](pics/9.png)
3. 接着对Bender的账户进行同样的sql注入尝试，通过翻评论拿到了Bender的邮箱为：`bender@juice-sh.op`
![alt text](pics/10.png)
4. 注入成功，成功登录bender账户。
![alt text](pics/11.png)