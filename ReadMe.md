# 第三章：基于容器技术的渗透测试靶场环境构建、

## 实验一：在 Harbor 上分享镜像

#### 步骤一：在本地构建 Harbor 镜像仓库
1. 首先下载dcoker-compose
![](./pics/1.png)
2. 然后下载harbor的压缩包
![](./pics/1.2.png)
3. 下载完成后对harbor压缩包进行解压缩
![](./pics/1.3.png)
4. 进入harbor目录下并修改harbor.yml文件当中部分内容，例如ip地址部分和端口号(这里我将端口号改成了5000，图片是改之前截的)。
![](./pics/1.4.png)
需要将如图画线部分注释掉避免报错。
![](./pics/1.4%20.1.png)
5. 在目录下运行```sudo ./install.sh```进行harbor部署
![](./pics/1.5.png)

#### 步骤二：向构建好的Harbor仓库推送镜像
1. 使⽤命令```docker login -u YOUR-USER-NAME```登录到 Harbor。
![](./pics/1.6.png)
2. 使⽤```docker tag```命令为getting-started 映像指定⼀个新名称。替换YOUR-USER-NAME 为你的 Docker ID。
```docker tag getting-started 192.168.56.101:5000/library/getting-started```

![](./pics/1.7.png)<br>
3. 运⾏```docker push```命令。如果没有向镜像名称添加tag，则Docker 使⽤ latest 作为标记。
```docker push 192.168.56.101:5000/library/getting-started```

![](./pics/1.8.png)

4. 在web端登录并查看push的镜像：
![](./pics/1.9.png)

## 实验二:查看并理解容器的文件系统

#### 步骤一：理解容器之间文件系统的相互隔离
1. 启动⼀个 Alpine 容器并访问其 shell。在容器中，创建⼀个 greeting.txt 包含 hello.
```docker run -it --name=mytest alpine```
![](./pics/2.1.png)
2. 运⾏新的 Alpine 容器，并使⽤该 cat 命令验证该⽂件是否不存在。
```docker run alpine cat greeting.txt```
应会看到类似于以下内容的输出，该输出指示新容器中不存在该⽂件。<br>
![](./pics/2.2.png)
3. 删除刚刚创建的容器<br>
![](./pics/2.3.png)

#### 步骤二：持久化存储容器中的数据库文件
1. 使⽤命令 docker volume create 创建卷。
```docker volume create todo-db```
![](./pics/2.4.png)
2. 再次停⽌并删除 TODO 应⽤容器，因为它仍在运⾏⽽不使⽤持久卷。
```docker rm -f <id> todo```
![](./pics/2.6.png)
![](./pics/2.5.png)
3. 启动 TODO 应⽤容器，但添加⽤于指定卷装载```--mount```的选项。为卷命名，并将其装载到```/etc/todos```容器中，该容器将捕获在路径上创建的所有⽂件。
    ```
    docker run -dp 127.0.0.1:3000:3000 --mount type=volume,src=todo-db,target=/etc/todos getting-started
    ```
    ![](./pics/2.7.png)

#### 步骤三：验证数据是否持久化存储
1. 容器启动后，打开应⽤程序并将⼀些项⽬添加到待办事项列表中。
![](./pics/2.8.png)
2. 停⽌并删除待办事项应⽤的容器。 使⽤```docker ps```获取 ID，然后使用```docker rm -f <id> ```将其删除。使⽤前⾯的步骤启动新容器。打开应⽤程序。检查新添加的数据是否仍然在列表中。
![](./pics/2.9.png)


## 实验三：使用绑定挂载

#### 步骤一：理解容器之间文件系统的相互隔离
1. 验证 getting-started-app ⽬录是否位于 Docker Desktop 的⽂件共享设置中定义的⽬录中。打开终端并将⽬录切换为getting-started-app⽬录。
![](./pics/3.1.png)
2. 运⾏以下命令，在具有绑定挂载的 ubuntu 容器中启动 bash。
    ```
    docker run -it --mount type=bind,src="$(pwd)",target=/src ubuntu bash
    ```
    ![](./pics/3.2.png)
3. 将⽬录更改为 src ⽬录,这是在启动容器时挂载的⽬录。列出此⽬录的内容将显示与主机上⽬录
getting-started-app 中的⽂件相同的⽂件。创建⼀个名为 myfile.txt 的新⽂件。
![](./pics/3.3.png)
4. 打开主机上的getting-started-app ⽬录，并观察 myfile.txt ⽂件
是否在⽬录中。
![](./pics/3.4.png)
5. 从主机中删除⽂件 myfile.txt。在容器中，再次列出 app ⽬录的内容。观察⽂件现在不⻅了。使⽤```Ctrl + D```停⽌交互式容器会话。
![](./pics/3.5.png)

#### 步骤二：构建一个使用绑定挂载的开发容器
1. 确保当前没有任何 getting-started 正在运⾏的容器。从 getting-started-app ⽬录中运⾏以下命令。
    ```
    docker run -dp 127.0.0.1:3000:3000 \
    -w /app --mount type=bind,src="$(pwd)",target=/app \
    node:18-alpine \
    sh -c "yarn install && yarn run dev"
    ```
    ![](./pics/3.6.png)
2. 使⽤ docker logs <container-id> 查看容器⽇志信息
![](./pics/3.7.png)

#### 步骤三：使用开发容器开发应用
1. 在 src/static/js/app.js ⽂件的第 109 ⾏，将“Add Item”按钮更改为简单地“Add”：
![](./pics/3.8.png)
2. 在 Web 浏览器中刷新⻚⾯，由于绑定挂载，应该⼏乎⽴即看到更改。
![](./pics/3.9.png)

