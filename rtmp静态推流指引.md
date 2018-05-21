## rtmp静态推流指引
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8090,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live",<br/> 
        "static_push":[{"master_prefix":"live", "upstream":"rtmp://192.168.10.100/"}]
        }<br/> 
    ]<br/> 
}<br/> 
* 配置"static_push"的master_prefix(必须配置)<br/> 
若有push到rtmp://127.0.0.1/live/xxxx的流都会被推送到upstream的地址中去
* 配置"static_push"upstream(必须配置)<br/> 
流会被push到upstream配置的url地址。

举例:<br/>  
利用ffmpeg推流: ffmpeg -re -i test.flv -c copy rtmp://127.0.0.1/live/stream <br/>  
服务器接收到rtmp的流后，会立即转推到地址rtmp://192.168.10.100/live/stream