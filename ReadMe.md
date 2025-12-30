# 第二章：渗透测试框架作业

## 实验环境

* 操作系统：Windows 11，Kali
* 软件：VScode，VirtualBox

## 实验任务

* 完成实验一、实验二和实验三
* 完成各实验对应的思考题

## 实验步骤

### 实验一：WHOIS查询

#### 查询截图：
![baidu](./pictures/baidu.png)
![qq](./pictures/qq.png)
![bing](./pictures/bing.png)
    
#### 思考一：
1. 
    通过执行WHOIS查询，可以查到：域名所有者信息、注册商信息、注册日期和到期日期、域名服务器信息、域名状态等信息.
2. 
* 攻击者可以使用WHOIS信息来进行社会工程攻击，即通过伪装身份或冒充合法实体来欺骗个人或组织，以获取敏感信息或进行其他恶意活动；
* 攻击者可以使用通过WHOIS查询获得的联系信息发送虚假电子邮件或消息，试图引诱受害者揭示密码、登录凭证或其他敏感信息.

### 实验二

#### 实验截图：
![1](./pictures/1.png)
![2](./pictures/2.png)

#### 思考二：
查询域名网址：[https://whois.cloud.tencent.com/](https://whois.cloud.tencent.com/)
1. 1. A记录：将域名映射到IPv4地址。包含目标主机的IPv4地址。
    2. AAAA记录：类似于A记录，但用于将域名映射到IPv6地址。包含目标主机的IPv6地址。
    3. SOA记录：包含有关域的权威信息，如域的管理员、域的主机名、域的序列号等。
    4. TXT记录：允许在域名中存储文本信息。通常用于验证域名所有权、提供SPF记录等。
    5. MX记录：用于指定接收域的电子邮件的邮件服务器。包含邮件服务器的域名和优先级。
    6. CNAME记录：将域名指向另一个规范的域名。通常用于创建域名的别名。包含目标主机的规范域名。
    7. PTR记录：用于反向DNS查找，将IP地址映射回域名。包含与IP地址关联的域名。
    8. NS记录：指定处理域名解析的权威DNS服务器。包含DNS服务器的域名。


2. 截图如下：
![2](./pictures/2.png)
![3](./pictures/3.png)
3. 以SOA类型为例，SOA记录包含有关域的权威信息，包括域的管理员、域的主机名等，这些信息可能成为攻击者进行社会工程学攻击的目标。此外，A记录和AAAA记录可能泄露与特定域名关联的主机的IP地址。攻击者可以使用这些信息进行目标识别和定位。
4. 1. 限制域传输权限：在DNS服务器配置中，限制对域传输的访问权限，确保只有授权的DNS服务器可以执行域传输。这通常是通过在DNS服务器配置中设置适当的访问控制列表或者使用访问控制机制来实现的。
    2. 使用防火墙：在网络边界部署防火墙，并配置以阻止外部未经授权的访问到DNS服务器。这有助于限制来自未受信任来源的域传输请求。
    3. 监控DNS日志：定期检查DNS服务器的日志，特别是关注与域传输相关的活动。及时检测到潜在的域传输问题，有助于快速采取防范措施。


### 实验三

####
1. dorking 实战1 —— 在美国国土安全部网站上查找预算`budget site:dhs.gov filetype:xls OR filetype:csv`

截图：
![d1](./pictures/d1.png)

下载查看：
![d11](./pictures/d11.png)

2. dorking 实战2 —— 伦敦房价`filetype:xls "house prices" AND "London"`

截图：
![d2](./pictures/d2.png)

下载查看：
![d21](/pictures/d21.png)

3. dorking 实战3 —— 查找印度政府的安全计划`filetype:doc "security plan" site:gov.in`

截图：
![d3](./pictures/d3.png)

下载查看：
![d31](./pictures/d31.png)

4. dorking 实战4 —— 查找某大学学生学号`intext:"学号" filetype:pdf site:XXXX.edu.cn`

截图：
![d4](./pictures/d4.png)

下载查看：
![d41](./pictures/d41.png)

#### 思考三：

1. 请整理常见的 dorking 关键词及其含义，数量不少于10个
    1. filetype: 指定文件类型，用于查找特定类型的文件。
    2. inurl: 链接搜索，返回那些网址 URL 里面包含指定关键词的页面。
    3. site: 指定域名，用于搜索特定网站的内容。
    4. intitle: 按标题搜索，用于查找页面标题中包含指定关键词的网页。
    5. intext: 寻找页面内容中指定的关键字。
    6. Index of: 以目录浏览的 web 网站，用于查找目录列表。
    7. link: 查找相关链接。
    8. related: 查找相关网站。
    9. admin：查找网站管理员登录入口。
    10. login: 查找登录管理界面。

2. 请在 Google Hacking Database (GHDB) 中查找 5 条前缀运算符不少于 3 个的 dork 示例，并解释对应 dork 的含义。
    1. Google Dork:` intitle:"phpinfo" site:*.com.* intext:"HTTP_HOST"`
    含义：在域名包含.com的网站，查找包含phpinfo的网站，且页面内容中包含 HTTP_HOST 的页面。
    2. Google Dork:` inurl:admin filetype:xls site:gov.in`
    含义：在gov.in的页面上，查找包含admin的网站，且文件类型为xls。
    3. Google Dork:` inurl:info.php intext:"PHP Version" intitle:"phpinfo()"`
    含义：查找包含info.php的网站，且页面内容中包含PHP Version，且标题中包含phpinfo()的页面。
    4. Google Dork: `site:.in intext:"Index of" intitle:"index of"`
    含义：在.in的页面上，查找页面内容中包含Index of，且标题中包含index of的页面。
    5. Google Dork: `site:.edu intext:"robotics" inurl:/research`
    含义：在.edu的页面上，查找页面内容中包含robotics，且页面链接中包含/research的页面。

3. 请发挥你自己的脑洞，还能进行哪些搜索语法的组合，实现在搜索引擎中实现你的既定目标？
    1. 搜索中国政府网站上面的关于信息安全的政策文件`intext:"信息安全" filetype:doc OR filetype:pdf site:gov.cn`
    2. 搜索中国传媒大学硕士复试名单`intext:"硕士复试名单" filetype:pdf OR filetype:xls site:cuc.edu.cn`
    3. 搜索山东省济宁市2022年政府预算报告`"2022年" filetype:pdf intext:"预算"  site:shandong.gov.cn`

4. 扩展：可借助搜索引擎，思考如何利用 dorking 辅助查找漏洞相关信息？
    1. 寻找敏感文件和目录：使用site:dorksite.com filetype:指定文件类型的语法，寻找特定网站上的敏感文件或目录，例如数据库备份文件、配置文件等。
    2. 查找未更新的软件或服务：使用intitle:"index of"和filetype:语法，查找特定软件或服务的文件，了解是否存在未修复的漏洞。