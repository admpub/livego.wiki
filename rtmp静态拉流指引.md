## rtmp静态拉流指引
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8090,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live",<br/> 
        "static_pull":[{"type":"rtmp",
	                    "source":"rtmp://192.168.10.100/live/123456",
	                    "app":"live",
	                    "stream":"654321"}
	                  ]
        }<br/> 
    ]<br/> 
}<br/> 
* 配置"static_pull"的type (必须配置)<br/> 
"type":"rtmp", 设置后表明网络协议类型是rtmp.(当前支持两种网络协议类型: rtmp和http-flv)
* 配置"static_pull"的source (必须配置)<br/> 
"source":"rtmp://192.168.10.100/live/123456",设置后表明程序启动后，自动去rtmp://192.168.10.100/live/123456拉流
* 配置"static_pull"的app和stream (必须配置)<br/> 
"app":"live"和"stream":"654321"，表明拉流成功后，会自动push到本地rtmp://127.0.0.1/live/654321地址

举例:<br/>  
* 先在192.168.10.100上建立rtmp服务
* 用ffmpeg推流到rtmp://192.168.10.100/live/123456
利用ffmpeg推流: ffmpeg -re -i test.flv -c copy rtmp://192.168.10.100/live/123456 <br/>  
* livego程序启动后，会自动去拉rtmp://192.168.10.100/live/123456流，并push到本地rtmp://127.0.0.1/live/654321 <br>
