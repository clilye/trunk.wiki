Vega server 开发说明
Table of Content
[[_TOC_]] 

* [Vega server 开发说明](#vega server 开发说明)
 * [Auth](#auth)

# Vega server 开发说明11
已app订购服务程序程序说明如何创建一个服务模块。

## 建立配置模型

## API路由
api/public.go 文件中增加API路由，例如增加 /apps 的GET 方法：

```go
"GET": {
			"/apps":                 authAdmin.wrap(apps.Get),
```
## Context 接口说明，Context完成配置事务的处理流程。
* Encode()
* Decode()
* VerifySave()
* DecodeVerifySave()， 先调用Decode(), 再调用VerifySave()

Rollback 处理流程

## Config

## Auth

# Vega server 开发说明


