##mongodb 使用范例
```javascript
//mongo数据库查询案例
var result = mongo.find(mo,"hygo_date");

console.log("-----------0-----------");
console.log(result); //返回的是表中多个数据,array类型
console.log("-----------0-----------end");

//mongo数据库插入单条JSON案例
var result1 = mongo.save(mo,"hygo_date",f);

console.log("-----------1-----------");
console.log(result1); //返回的是 {"n":1,"ok":1}
console.log("-----------1-----------end");

var arry = [];
arry[0] = f;
arry[1] = f.arg;
//mongo数据库插入多条JSON案例
var result2 = mongo.insertMany(mo,"hygo_date",arry);

console.log("-----------2-----------");
console.log(result2);
console.log("-----------2-----------end");

var where = {"func":"test_mongo"};

//mongo数据库修改表中指定的JSON案例
var result3 = mongo.updateOne(mo,"hygo_date",{"func":"hhhhhh"},where);

console.log("-----------3-----------");
console.log(result3); //返回{ n: 0, nModified: 0, ok: 1 },
console.log("-----------3-----------end");

//mongo数据库删除表中指定的JSON案例
var result4 = mongo.deleteOne(mo,"hygo_date",where);

console.log("-----------4-----------");
console.log(result4);
console.log("-----------4-----------end");


```