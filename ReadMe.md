# 第三章：基于容器技术的渗透测试靶场环境构建

## 实验一：使用反弹Shell利用CVE-2018-7600

### 步骤一
* 构建可以接受外部传入利用命令的 Python 利用代码
![alt text](img/1.png)

### 步骤二
* 基于上述利用代码，完成漏洞存在性证明
![alt text](img/2.png)

### 步骤三
1. 在你的kali中，使⽤nc监听⼀个端⼝<br>
![alt text](img/3.png)
2. 将执⾏的命令转换为 base64
![alt text](img/4.png)
3. 打开⼀个新终端，利⽤PoC脚本完成反弹Shell
![alt text](img/5.png)
