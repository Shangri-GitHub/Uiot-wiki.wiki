#### 除了大家熟知的维基百科，很多网站都有类似的百科功能，例如 GitHub。虽然 GitHub 是一个代码托管网站，并且网站的功能和开发关联性很大。Github Wiki 是 Repository （代码仓库）下面的一部分，主要是被开发者用来放置项目文档。

##### 但这一点也不妨碍我们使用 GitHub 提供的 Wiki 来整理和归类文档。使用起来也十分简单，只要在 GitHub 网页上随手新建一个项目然后选择「Wiki」就可以开始编辑。

![](https://cdn.sspai.com/2018/09/14/5de20d0f0d50daaac6abeab55f511d86.jpg?imageView2/2/w/1120/q/90/interlace/1/ignore-error/1)

使用 Github Wiki 有两个好处。第一，由于 GitHub Wiki 是基于代码仓库的，只要你的 GitHub 账户还在，就不用担心会文档丢失。第二，GitHub Wiki 的编辑器十分简洁，很适合用来作整理和归类文件。

在这里，我还要介绍一种编辑 GitHub Wiki 的方法，因为使用 GitHub 的用户可能更熟悉命令行，GitHub Wiki 可以借助开源工具 gollum 通过命令行提交维基页面。

gollum 的 [安装](https://github.com/gollum/gollum/wiki/Installation) 和使用都比较简单，大家不妨动手试试。首先，安装 gollum 需要在终端输入以下命令：
```
sudo brew install icu4c
gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
gem install gollum

```



安装完成后，先得把 GitHub 上仓库新建的 Wiki 克隆到本地，然后在本地使用 gollum 自带的网页编辑器进行编辑，最后上传 GitHub。

在输入 clone 命令之前，我们需要要先认识一下 Github Wiki 的地址。一个典型的仓库地址就像git@github.com:abc/project.git 这样，而 Github Wiki 的地址只需要加上 .wiki 的后缀。


试着在终端里输入以下命令：

```
git clone git@github.com:abc/project.wiki.git wiki #请替换ssh地址
gollum
```

如果有看到 INFO WEBrick::HTTPServer#start: pid=#### port=####这样的提示，就可以按照提示在浏览器输入 127.0.0.1:port 。

到这里，你就顺利地进入 gollum 的网页编辑器。

编辑好文档后，输入以下命令完成提交文档：

```
cd wiki
git add .
git commit -am"提交试试"
git push
```