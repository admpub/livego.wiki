## push结束事件启动配置
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8090,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live",<br/> 
        "exec_push_done":["./helloworld1", "./helloworld2"]
        }<br/> 
    ]<br/> 
}<br/> 
* 配置"exec_push_done"执行程序列表 (必须配置)<br/> 
"exec_push_done":["./helloworld1", "./helloworld2"], 两个可执行程序./helloworld1和./helloworld2被加入列表。一旦有直播流push结束后，触发事件启动进程./helloworld1和./helloworld2

举例:<br/>  
* 配置"exec_push_done":["./helloworld1", "./helloworld2"]
* 用ffmpeg推流到rtmp://192.168.10.100/live/123456
利用ffmpeg推流: ffmpeg -re -i test.flv -c copy rtmp://192.168.10.100/live/123456 <br/>  
* 结束ffmpeg推流
* 服务器发现push结束后，会触发启动两个进程执行两个命令：</br>  
./helloworld1 -f live/123456 <br/>  
./helloworld2 -f live/123456