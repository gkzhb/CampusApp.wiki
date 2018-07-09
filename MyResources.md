## Note the message about files in [MyResources](https://github.com/zhb896579388/CampusApp/tree/master/MyResources)
### jwfw.pcapng
* 用 `wireshark` 打开,在筛选中输入 `http` 来筛选出http协议的包,右键 `Follow` -> `Http Stream` 可查看这个TCP连接的所有包
    > 注：默认的 ASCII 编码不能查看中文，只会显示乱码或者点，改为 UTF-8 编码才可正确显示中文
* 数据说明:

    * No. |数据信息
      :-:|:-:
      40-278|登录界面
      1063-1441|进入界面
      2023-2268|打开课表
    * No. |数据内容
      :-:|:-:
      51|GET请求
      183|返回GET请求,并提供route和JSESSIONID的cookie信息
      1077|发送POST登录请求
      1089|返回登录POST的响应
      2225|发送POST请求课表内容
      2255|返回课表HTML信息


* wireshark 筛选:
    * `http.request.method==POST`  筛选POST请求