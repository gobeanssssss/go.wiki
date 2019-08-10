* 1 确定GOPATH环境变量已经设置好，然后在GOPATH下创建src目录，在src目录下建立项目 
* 2 在goland的建立好的目录下面打开Terminal
* 3 运行$env:GO111MODULE="on" 命令 //应该是打开mod 模式
* 4 运行$env:GOPROXY="https://goproxy.io" 命令 //设置go从这个仓库下载包 
* 5 运行go get github.com/gin-gonic/gin 命令 开始下载gin包 
* 6 此时在GOPATH/src目录下会出现pkg/mod文件 ，里面是你使用go mod下载的包 
* 7 查看goland目录，此时目录下出现了go.sum文件， //不知道是干啥的，但出现这个证明下载成功 
* 8 查看goland目录，此时目录下go.mod文件里面出现了require github.com/gin-gonic/gin v1.4.0 // indirect 证明依赖添加成功 
* 9 在main.go文件开始使用gin