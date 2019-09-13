# 基于Hexo的Github Pages个人博客搭建教程
<!-- TOC -->

- [1. Hexo安装及配置](#1-hexo安装及配置)
  - [1.1. Hexo简介](#11-hexo简介)
  - [1.2. Node.js及Hexo安装](#12-nodejs及hexo安装)
    - [1.2.1. Node.js](#121-nodejs)
    - [1.2.2. Hexo安装](#122-hexo安装)
  - [1.3. Hexo配置](#13-hexo配置)
    - [1.3.1. 创建Hexo博客工程](#131-创建hexo博客工程)
    - [1.3.2. Hexo的配置](#132-hexo的配置)
  - [1.4. 安装评论插件](#14-安装评论插件)
  - [1.5. 安装文章浏览统计插件](#15-安装文章浏览统计插件)
  - [1.6. 安装博客流量分析](#16-安装博客流量分析)
- [2. 上传Hexo到github.io](#2-上传hexo到githubio)
- [3. 发布个人博客](#3-发布个人博客)
- [4. Hexo相关命令详解](#4-hexo相关命令详解)

<!-- /TOC -->
## 1. Hexo安装及配置

### 1.1. Hexo简介

[Hexo](https://hexo.io)是一个基于Node.js的快速、简洁且高效的博客框架，它具有如下特点：

- 超快速度

    Node.js 所带来的超快生成速度，让上百个页面在几秒内瞬间完成渲染。

- 一键部署

    只需一条指令即可部署到 GitHub Pages, Heroku 或其他网站。

- 支持Markdown

    Hexo 支持 GitHub Flavored Markdown 的所有功能，甚至可以整合 Octopress 的大多数插件。

- 丰富的插件

    Hexo 拥有强大的插件系统，安装插件可以让 Hexo 支持 Jade, CoffeeScript。

### 1.2. Node.js及Hexo安装

Hexo是基于Node.js的，而且blog管理是通过git管理的，所以Hexo需要安装Node.js和git，git的安装在此不再赘述。

#### 1.2.1. Node.js

- Windows

  1. 下载安装包

        首先从官网下载页面<https://nodejs.org/zh-cn/download>下载安装包，此处以便携式包为例，假如选用安装包方式，则直接双击安装后，跳到第4步校验Node.js是否有效安装即可

        ![Node.js下载页面](https://raw.githubusercontent.com/wiki/CyrilTaylor/CyrilTaylor.github.io/%E5%9F%BA%E4%BA%8EHexo%E7%9A%84Github-Pages%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B/resources/Node.js%E4%B8%8B%E8%BD%BD%E9%A1%B5%E9%9D%A2.png)

        便携式包名字为Windows 二进制文件 (.zip)，可以根据自己的系统版本，选择32位或者64位的。

  2. 解压安装包到想放置的目录
  3. 将目录加入到Path全局变量中

        将Node.exe文件所在的目录加入到Path全局变量(控制面板->系统与安全->系统->高级系统设置->环境变量->系统变量->Path->编辑)中

  4. 校验Node.js是否有效安装

        在任意位置打开PowerShell或者CMD，输入node -v，假如正确显示版本号，则表示安装成功

        ![Node.js版本号](https://raw.githubusercontent.com/wiki/CyrilTaylor/CyrilTaylor.github.io/%E5%9F%BA%E4%BA%8EHexo%E7%9A%84Github-Pages%E4%B8%AA%E4%BA%BA%E5%8D%9A%E5%AE%A2%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B/resources/Node.js%E7%89%88%E6%9C%AC%E5%8F%B7.png)

- Ubuntu

    Ubuntu可以直接通过命令行的方式安装Node.js和npm

    ```shell
    sudo apt-get install nodejs npm
    ```

#### 1.2.2. Hexo安装

- 对于初级用户，可安装hexo-cli

    ```shell
    npm install -g hexo-cli
    ```

- 对于高级用户，则可以安装hexo

    ```shell
    npm install -g hexo
    ```

### 1.3. Hexo配置

#### 1.3.1. 创建Hexo博客工程

初始化Hexo，后面的目录是非必须的，假如没有，则以当前目录(./)初始化Hexo工程

```shell
hexo init <dir>
```

生成Hexo工程之后，可以用如下命令将其编译成静态页面，然后启动服务，进行本地预览

```shell
hexo generate # 生成静态网页，可简写为hexo g
hexo server # 启动服务
```

#### 1.3.2. Hexo的配置

1. 工程目录结构

    ```txt
    .
    ├── _config.yml     # 网站的配置信息
    ├── db.json
    ├── package.json    # 应用程序的信息。EJS,Stylus和Markdown renderer已默认安装
    ├── scaffolds       # 模版文件夹。新建文章时，Hexo会根据scaffold来建立文件。
    │   ├── draft.md
    │   ├── page.md
    │   └── post.md
    ├── source          # 资源文件夹是存放用户资源的地方。除_posts文件夹之外，开头命名为_(下划线)的文件/文件夹和隐藏的文件将会被忽略。Markdown和HTML文件会被解析并放到public文件夹，而其他文件会被拷贝过去。
    │   └── _posts
    │       └── hello-world.md
    └── themes          # 主题 文件夹。Hexo 会根据主题来生成静态页面。
    ```

2. 配置Hexo主题

    在[官方主题](https://hexo.io/themes)页面罗列了非常多的主题，可以根据自己的爱好选择一个主题，然后下载到themes文件夹，具体的可以参考主题的帮助说明

### 1.4. 安装评论插件

### 1.5. 安装文章浏览统计插件

### 1.6. 安装博客流量分析

## 2. 上传Hexo到github.io

## 3. 发布个人博客

## 4. Hexo相关命令详解
