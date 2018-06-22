## Note the message about files in [MyResources](https://github.com/zhb896579388/CampusApp/tree/master/MyResources)
### jwfw.pcapng
* 用`wireshark`打开,在筛选中输入`http`来筛选出http协议的包,右键`Follow`->`Http Stream`可查看这个TCP连接的所有包
* 数据说明:

    * No. |数据内容
      :-:|:-:
      40-278|登录界面
      1063-1441|进入界面
      2023-2268|打开课表
      2255|返回课表HTML信息
      2225|请求课表内容
* wireshark 筛选:
    * `http.request.method==POST`  筛选POST请求