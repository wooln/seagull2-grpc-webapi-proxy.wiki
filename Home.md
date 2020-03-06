# Summary
用于把grpc该代理成http webapi的类库

## GO换grpc-grpcgateway搭建
### 1. 安装golang版本
去官网 https://golang.google.cn/ 下载windows版本go1.12.16.windows-amd64.msi
按照向导安装即可，完成后在cmd中运行go version进行检查

### 2.设置官方源的代理
由于官方源隶属于google域名，被墙了，安装依赖包需要先设置代理，选用哪个代理可根据自己喜好，如https://goproxy.io/，和阿里云的
1.  设置到环境变量中（推荐）
GO111MODULE=on
GOPROXY=https://goproxy.io/
2. 或powersehll中临时设置：
$env:GO111MODULE="on"
$env:GOPROXY="https://goproxy.io/"

### 3.编译go的简单项目
1. 克隆go的小项目 http://alm-tfs.sinooceangroup.com:8080/tfs/Seagull2Collection_GIT/Tutorial/_git/GoDemo
2. 进入GoDemo目录，cmd中运行go build
3. 运行.\demo.exe

### 4.安装proto编译工具
1. 下载protoc的windows版
https://github.com/protocolbuffers/protobuf/releases 页面上的protoc-3.11.3-win64.zip
2. 解压，将其bin添加到环境变量的PATH中
3. cmd中运行protoc --version进行检查

### 5. 安装proto编译工具插件
1. 运行以下三句：
go get -u github.com/grpc-ecosystem/grpc-gateway/protoc-gen-grpc-gateway
go get -u github.com/grpc-ecosystem/grpc-gateway/protoc-gen-swagger
go get -u github.com/golang/protobuf/protoc-gen-go
2. 检查下载的文件：dir  %GOPATH%\bin下应出现三个文件
protoc-gen-grpc-gateway.exe
protoc-gen-swagger.exe
protoc-gen-go.exe
3. 确保%GOPATH%\bin已包含在PATH中

### 6.下载依赖的grpc-gataeay proto文件
1. 创建目录%GOPATH%\src\github.com\grpc-ecosystem\
2. git clone https://github.com/grpc-ecosystem/grpc-gateway.git 到上面的目录
3. 进入%GOPATH%\src\github.com\grpc-ecosystem\grpc-gateway\, 迁出到v1.9.3版本：git checkout v1.9.3（非必须，根各相关工具链的版本配套情况）

### 7.至此，只需操作一次的环境搭建完毕，即可编译

### 8.使用powershell运行项目下的compile.ps1文件进行编译,
如： http://alm-tfs.sinooceangroup.com:8080/tfs/Seagull2Collection_GIT/Seagull2Infrastructure/_git/Seagull2.Utility.Rpc?version=GBfeature-windows-go-build




## seagull2-grpc-webapi-proxy Usage

1. import本类库
2. 准备和引入[grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway/)生成的go文件
3. 准备配置文件，务必修改服务名，根据需要配置Mapping
```
{
	"Name": "服务名称",
	"DisplayName": "服务显示名",
	"Description": "服务描述",
	
    "WebAPIPort":"如:8081, 代称成webapi的端口, 不要缺少前面的冒号",
	"GrpcEndpointMapping": {
		"Greeter" : "localhost:8080",
		"GreeterNew" : "localhost:8080"
	},
	
	"Stderr": "C:\\builder_err.log",
	"Stdout": "C:\\builder_out.log"
}
```
5. 调用Proxy, 传入[]RegisterAction类型的参数, EndpointKey为配置文件中的GrpcEndpointMapping对应的Key
```
package main

import (	
	proxyLib "github.com/wooln/seagull2-grpc-webapi-proxy"
	gw "Foo_Contracts"
)

func main()  {
	actions := []proxyLib.RegisterAction {
		proxyLib.RegisterAction{
			Action: gw.RegisterGreeterHandlerFromEndpoint, //grpc-gateway生成的
			EndpointKey: "Greeter",//对应配置文件中的GrpcEndpointMapping的Key
		},		
		proxyLib.RegisterAction{
			Action: gw.RegisterGreeterNewHandlerFromEndpoint,
			EndpointKey: "GreeterNew",
		},		
	}
	proxyLib.Proxy(actions)
}
```
