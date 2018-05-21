## rtmp动态推流指引
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8090,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live"<br/> 
        }<br/> 
    ]<br/> 
}<br/> 
* 配置"httpoper": "enable"，使能http控制;
* 配置"operport": 8090，设置http控制端口为8090

#### 启动推流:<br/> 
通过http客户端发送http命令：
curl -v "//http://127.0.0.1:8090/control/push?&oper=start&app=live&name=stream_local&url=rtmp://192.168.16.136/live/stream_remote" <br/> 
服务器收到http命令后的操作：
- pull本地rtmp://127.0.0.1/live/stream_local的流
- 然后push流到rtmp://192.168.16.136/live/stream_remote

#### 停止推流:<br/>  
通过http客户端发送http命令, 设置oper为stop, 
curl -v "//http://127.0.0.1:8090/control/push?&oper=stop&app=live&name=stream_local&url=rtmp://192.168.16.136/live/stream_remote" <br/> 
服务器收到http命令后的操作：
停止推流到远端rtmp服务地址.