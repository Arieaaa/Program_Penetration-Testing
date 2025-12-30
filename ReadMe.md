# 实验一

**使用Hashcat 进⾏ Hash 破解**
- 构建 md5 hash 样本，为"12345678"⽣成⼀个hash值，并存储在passwd.hash⽂件中<br>
![alt text](./pictures/a.png)
<br>

- 查看 passwd.hash文件内容，输出为：25d55ad283aa400af464c76d713c07ad<br>
![alt text](./pictures/b.png)
<br>
- 准备⼀个常⽤字典,将其解压并复制到当前目录<br>
![alt text](./pictures/c.png)
<br>
- 使⽤ hashcat 破解哈希值。-m 0 指定 MD5 算法。 -a 0 指定攻击模式
为字典。<br>
![alt text](./pictures/d.png)
<br>
------
# 思考一
**1.在Hashcat 的⼀些常见使用示例⼀节中，每⼀种攻击模式（Attack-Mode）的
含义是什么？分别可以处理什么情况下的问题？**

|             | 定义  | 使用场景    |
|    :----:   |    :----:   |    :----:   |
| Wordlist<br>(字典攻击)     | 使用预先准备好的字典文件进行破解      | 基于密码可能性已知，如常见密码、弱密码等  |
| Wordlist+Rule<br>(字典攻击+规则)  |使用字典文件和用户定义的规则进行破解。每个规则都会对字典文件中的每个密码进行变换，生成新的密码组合 | 基于字典攻击且知道密码部分规律时 |
| Brute-force<br>(暴力破解)  |使用暴力方法逐个尝试所有可能的密码组合，直到找到正确的密码|无法使用常见字典攻击|
| WCombinator<br>(组合攻击)  |使用两个或多个字典文件中的密码进行组合，生成新的密码组合进行破解|密码由多个单词组合而成 |

**2.对于Brute-Force这种攻击模式，当知道⽬标密码的特定格式后，应该如何构建 Hashcat 的参数和语法？请给出⼀个合理的⽰例格式，并针对这种⽰例格式给出对应的 Hashcat 命令。**

**例如：密码的格式为八位，其中第⼀二位是数字，第三四位是小写字母，第五六位是大写字母，最后两位是已知的字符pd。请首先自行构造⼀个符合自定义密码格式的密码样例，然后使用hash函数计算其哈希值，并使用Hashcat的Brute-Force攻击模式完成对于获得的哈希值的破解。**
- 密码的格式为八位，其中第⼀二位是数字，第三四位是小写字母，第五六位是大写字母，最后两位是已知的字符pd。密码设定为"95adPNpd"。
执行`echo -n "95adPNpd"| md5sum  > passwd.hash `生成对应哈希值存储在passwd文件中
- 根据已知密码格式构建Hashcat命令：`hashcat -a 3 -m 300 --force passwd1.hash ?d?d?l?l?u?upd       `
---
# 实验二
**1.破解加密的 ZIP ⽂件**
- 创建⽬录及其中的⽂件<br>
![alt text](./pictures/e.png)
<br>

- 创建⼀个带密码的压缩包<br>
![alt text](./pictures/f.png)
<br>

- 计算 ZIP ⽂件密码的哈希值，并将其存储在 zip.hashes ⽂件中<br>
![alt text](./pictures/g.png)
<br>

- 使⽤ Single Crack Mode 破解密码<br>
![alt text](./pictures/h.png)
<br>

- 清除john破解历史记录<br>
![alt text](./pictures/i.png)
<br>

**2. 破解 Linux 密码**
- 在 Kali Linux 上创建⼀个新⽤户,给新⽤户⼀个弱密码<br>
![alt text](./pictures/l.png)
<br>
- 为所有⽤户 Unshadow Linux系统的密码哈希，存储到lin.txt⽂件中，仅将新⽤户的⽤户名和密码导出到新⽂件 (lin1.txt)<br>
![alt text](./pictures/m.png)<br>
- 使⽤john破解密码<br>
![alt text](./pictures/n.png)<br>
- 清理新⽤户user1<br>
![alt text](./pictures/o.png)<br>

---
# 思考二
1. 在实验破解加密的 ZIP ⽂件中，如果知道密码是8位数字，应该如何使⽤
John the Ripper 进⾏破解？
<br>根据八位数字这一信息进行构建：`john --mask=?d?d?d?d?d?d?d?d zip.txt`
2. 如何使⽤ John the Ripper 破解加密的 PDF ⽂件?
<br>命令如下：
`./pdf2john.pl woainia.pdf > hash.txt`<br>
`john hash.txt`
3. 扩展：使⽤ John the Ripper 完成 n00bzCTF2023 的题⽬ Crack & Crack:
参考链接：Crack & Crack
Tips: 官⽅ Writeup 中使⽤了 pdfcrack，本次作业需要使⽤ John the 
Ripper 完成。

<font color="red"># 1.下载对应压缩包到当前目录</font>
<br>`wget https://github.com/n00bzUnit3d/n00bzCTF2023-OfficalWriteups/blob/985ddb5eb8498a408a44b0fcefb842f644618ab0/Forensics/Crack%20%26%20Crack/attachments/flag.zip`<br>
<font color="red"># 2.计算 ZIP ⽂件密码的哈希值，并将其存储在 flag_zip.hashes ⽂件中</font>
<br>`zip2john flag.zip > flag_zip.hashes`<br>
<font color="red"># 3.使⽤ Single Crack Mode 破解密码</font>
<br>`john zip.hashes`<br>
<font color="red"># 5.清除 john 破解历史记录</font>
<br>`rm ~/.john/john.pot`<br>
<font color="red"># 6. 使⽤ RockYou 字典破解密码得到密码1337h4x0r</font>
<br>`john --wordlist=rockyou.txt flag.zip.hashes`<br>
<font color="red"># 7. 得到密码对 ZIP 文件解密，得到一个有密码的 PDF 文件</font>
<br>`unzipunzip flag.zip`<br>
<font color="red"># 8.生成 pdf 文件的 hash，并使用 john 破解，得到密码noobmaster</font>
<br>`./pdf2john flag.pdf > flag_pdf.hash`
<br>`john --wordlist=rockyou.txt flag_pdf.hash`<br>
<font color="red"># 9.打开PDF获得 flag </font>
<br><b>flag:<b> `n00bz{CR4CK3D_4ND_CR4CK3D_1a4d2e5f}`<br>