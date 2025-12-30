# 动手实践文件上传漏洞！

## 实验一：DVWA - Vulnerability: File Upload - Low

### 安装DVWA靶场
1. 创建以下 Dockerfile
```
FROM vulnerables/web-dvwa
RUN sed -i ‘s/allow_url_fopen = Off/allow_url_fopen = On/’
/etc/php/7.0/apache2/php.ini && sed -i ‘s/allow_url_include =
Off/allow_url_include = On/’ /etc/php/7.0/apache2/php.ini
```
![alt text](pics/1.png)<br>
2. 构建 DVWA 镜像及容器<br>
`docker pull vulnerables/web-dvwa`<br>
`docker build --tag my_dvwa .`<br>
`docker run --rm -it -d -p 4090:80 my_dvwa`<br>
Username: admin
Password: password<br>
![alt text](pics/2.png)<br>
![alt text](pics/3.png)<br>
![alt text](pics/4.png)<br>
![alt text](pics/5.png)<br>

### 步骤一：
1. 尝试上传任意文件，使用其正常功能。
2. 尝试上传一个phpinfo文件，验证上传的phpinfo文件是否可执行。
```
<?php
// Show all information, defaults to INFO_ALL
phpinfo();
?>
```
![alt text](pics/6.png)
![alt text](pics/8.png)
![alt text](pics/7.png)
3. 尝试上传一个 Web Shell 文件
`https://github.com/artyuum/simple-php-web-shell/blob/master/index.php`
![alt text](pics/12.png)
4. 验证是否可以执行任意命令
![alt text](pics/9.png)
![alt text](pics/10.png)

###  步骤二:分析漏洞原因
```
<?php
if( isset( $_POST[ 'Upload' ] ) ) {
    // Where are we going to be writing to?
    $target_path = DVWA_WEB_PAGE_TO_ROOT .
"hackable/uploads/";
    $target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ]
);
    // Can we move the file to the upload folder?
    if( !move_uploaded_file( $_FILES[ 'uploaded' ][ 'tmp_name'], $target_path ) ) {
        // No
        echo '<pre>Your image was not uploaded.</pre>';
    }
    else {
        // Yes!
        echo "<pre>{$target_path} succesfully uploaded!</pre>";
    }
}
?>
```
![alt text](pics/11.png)
### 步骤三：使用 Burpsuite 抓包查看通信流量
* 上传 phpinfo 文件的请求。
![alt text](pics/13.png)
成功抓取

## 实验二：DVWA - Vulnerability: File Upload - Medium

### 步骤一：
1. 尝试上传 Web Shell，发现上传失败。
2. 查看源码，查找过滤规则。发现对于文件类型做出了限制，要求必须是"image/jpeg" 或者 "image/png"。
![alt text](pics/17.png)
3.  在 Burpsuit 的 Repeater 中，将请求头中的 Content-Type: application/x-php修改为 Content-Type: image/png，再次尝试发送上传 Web Shell 的请求。
![alt text](pics/14.png)
![alt text](pics/15.png)
![alt text](pics/16.png)

## （扩展）实验三：DVWA - Vulnerability: File Upload High
1. 尝试上传 Web Shell，发现上传失败。
![alt text](pics/18.png)
2. 查看源码，查找过滤规则。发现对于⽂件后缀做出了限制，要求必须是jpg、jpeg 或者 png，⽂件⼤⼩必须⼩于100000字节
![alt text](pics/19.png)
3. 代码通过 getimagesize( $uploaded_tmp ) 函数，取了图片文件的大小，也就是说，上传的文件必须符合图片的文件头信息。因此，需要将webshell防止在一个可以正常上传的图片的后面，才能通过校验。
    1. 在图片文件的最后面直接添加php代码
    ![alt text](pics/20.png)
    2. 将添加了php文件后的图片文件上传
    ![alt text](pics/21.png)
4. 当上传成功后，访问上传文件路径，发现显示了一张图片，上传的webshell并没有被执行，请思考这种情况应该如何解决？
    1. 为了将图片中的php文件执行，需要修改难度为low，然后进行文件包含攻击
    ![alt text](pics/22.png)
    2. 在此页面中可以发现在网址的`page=`后面即为打开的目录，因此可以将文件上传攻击中上传成功时获得的目录复制到`page=`后面来打开并执行php代码
    3. 加上`page=`后可以得到页面
    ![alt text](pics/23.png)
    输入命令可以正常运行