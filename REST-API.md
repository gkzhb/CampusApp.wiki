# REST API

关于 RESTful API，参见[RESTful API 设计指南 - 阮一峰的网络日志](http://www.ruanyifeng.com/blog/2014/05/restful_api.html)

## API 概况

### API 访问域名

```
https://campus.gkzhb.top
```

### JSON 格式

以下是 GET 请求 `https://campus.gkzhb.top` 返回的结果，其它除特殊说明的情况返回结果都是这个 JSON 格式，其中的 `message` 信息会随请求的不同而有所不同，具体内容参见 API 详细参数；

```
{
"timestamp":	"2019-06-29T06:41:23.683+0000",
"status":		404,
"error":		"Not Found",
"message":		"No message available",
"path":			"/"
}
```

参数名称|含义
---|---
`timestamp`|时间戳
`status`|HTTP 请求返回状态码
`error`|错误信息
`message`|数据
`path`|HTTP|请求访问路径


## API 访问路径和功能简介

URL|HTTP|功能
---|---|---
`/login`|POST|登录
`/register`|POST|注册
`/userinfo`|GET|获取登录用户的帐号信息
`/map/info`|POST|获取附近的人和活动信息
`/message`|GET|获取新消息
`/message`|POST|发送消息

## API 详细参数

### /login

### /register

### /userinfo

### /map/info

### /message

