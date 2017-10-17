##阿里云连接mongodb方法
```javascript
    //阿里云mongodb连接字符串
	var url = 'mongodb://dds-wz9fbdcb688f7c641.mongodb.rds.aliyuncs.com:3717,dds-wz9fbdcb688f7c642.mongodb.rds.aliyuncs.com:3717/dddd?replicaSet=mgset-4518701';
	//创建连接
	var ali_mo_db = mongo.ali_open(url,'root','Zyd123456');

	if(ali_mo_db == null){
		return p;	//null=连接失败
	}

	//保存数据
	if(mongo.save(ali_mo_db,'testTable',body) == null){
		return p;
	}
	//关闭连接
	ali_mo_db.close();




       //var logs = mongo.save(mongodb,'logs',data);

        //mongo.find(mo,'aaa',{"a":"b"});

```