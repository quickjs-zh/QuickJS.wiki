本文介绍在Linux（Ubuntu）下编译QuickJS

## 安装基础编译环境

在Ubuntu命令行中执行

```
sudo apt-get install -y build-essential gcc-multilib
```
这个命令安装编译基础环境。

## 编译QuickJS

现在我们编译QuickJS，首先我们配置下`Makefile`中的

```
prefix=/home/llgoer/quickjs
```

然后执行`make install`进行编译，完成编译后则在`/home/llgoer/quickjs`目录下看到quickjs相关的可执行文件。

## 常见问题

可以在[QuickJS中文Issues](https://github.com/quickjs-zh/QuickJS/issues)中提出。