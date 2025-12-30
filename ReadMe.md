# 实验
---
## Docker安装及配置实验
---
### 实验一：安装并配置Docker

1. 添加 Docker 官⽅源
![](./pictures/1.png)
2. 导入gpg密钥
![](./pictures/2.png)
3. 安装最新版本的 docker-ce
![](./pictures/3.png)
![](./pictures/4.png)
4. 添加 Docker 服务开机自启动
![](./pictures/5.png)
5. 将⾃⼰添加到docker组以使⽤docker⽽不使⽤sudo,重新登录或切换⽤户组,重启docker服务
![](./pictures/6.png)
6. 验证 Docker 已经安装成功
![](./pictures/7.png)
---
## Docker基础使用
---
### 实验二：Docker 常用操作练习

1. 使⽤``` docker pull ```命令从镜像仓库拉取镜像
![](./pictures/a.png)
2. 列出本地镜像并查看镜像信息
![](./pictures/b.png)
3. 创建⼀个放在后台运⾏的容器
![](./pictures/c.png)
4. 列出正在运⾏的容器
![](./pictures/d.png)
5. 停⽌刚刚创建的容器,再启动已停⽌的容器
![](./pictures/e.png)
6. 查看容器⽇志
![](./pictures/f.png)
7. 进⼊容器的 shell
![](./pictures/g.png)
8. 查看容器信息
![](./pictures/h.png)
9. 删除容器
![](./pictures/i.png)
---
## 构建一个属于你自己的容器化应用
---
### 实验三：将应用程序容器化
* 步骤一：下载应用程序源代码
    1. clone 应⽤程序源代码
    2. 查看目录结构
    ![](./pictures/j.png)
* 步骤二：构建应用程序镜像
    1. 在 getting-started-app 目录中与 package.json 文件相同的位置，创建一个名为 Dockerfile 的文件
    2. 使用文本编辑器或代码编辑器，将以下内容添加到 Dockerfile 中：
    ```
    # syntax=docker/dockerfile:1
    FROM node:18-alpine
    WORKDIR /app
    COPY . .
    RUN npm install -g node-gyp
    RUN yarn install --production
    CMD ["node", "src/index.js"]
    EXPOSE 3000
    ```
    3. 在终端中，确保位于 getting-started-app 目录中。
    4. 构建镜像
    ![](./pictures/k.png)
    ![](./pictures/l.png)
* 步骤三：启动应用程序容器
    1. 使用 docker run 命令运行容器并指定刚刚创建的映像的名称:
    2. 几秒钟后，打开 Web 浏览器访问 http://localhost:3000应该会看到你的应用程序
    3. 在终端中运行以下 docker ps 命令以列出你的容器
    ![](./pictures/m.png)
    ![](./pictures/n.png)

