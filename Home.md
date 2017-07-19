# dva_v0说明
> 在研究完整体工作流程后，保存现有工作成果。接入跟新后的内容

#### 备份说明
> - 源代码新建了一个dva_v0的分支，并附有tag v0.0.0  
> - docker镜像全部存储在dockerhub的个人账号里面：nanqiangyipo/dva、nanqiangyipo/rabbitmq、nanqianghyipo/postgres
> - pycharm的设置：
> - 首先新建一个链接到dvadocker的解释器；
> - 在运行界面设置环境变量   
> ```-p :8080:8080/tcp   
> --link dva-pg:db   
> -e DOCKER_MODE=true   
> -e RABBIT_HOST=rabbit   
> -e RABBIT_USER=dvauser    
> -e RABBIT_PASS=localpass    
> -e DB_HOST=db    
> -e DB_NAME=postgres    
> -e DB_USER=pgdbuser   
> -e DB_PASS=pgdbpass   
> -e LAUNCH_SERVER=1   
> -e LAUNCH_Q_qindexer=1   
> -e LAUNCH_Q_qretriever=1   
> -e LAUNCH_Q_qextract=1   
> -e TEST=1   
> -e LAUNCH_Q_qdetector=1   
> -e LAUNCH_Q_qfaceretriever=1   
> -e LAUNCH_Q_qfacedetector=1    
> ```   
> - 到docker文件夹下面使用docker-compose up启动消息队列和数据库容器
> - 启动后需要手动启动消息队列中的consumer，采用fab管理： ```fab launch_queues_env```