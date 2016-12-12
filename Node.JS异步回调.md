###Node.Js异步和回调
Node.Js是以JavaScript为基础的，特点就是异步，其I/O操作都是异步执行的。

但是这样存在一些问题，比如数据库查询的时候

```
function login (query) {

	var username = querystring.parse(query).username; //获取用户名
	var password = querystring.parse(query).password; //获取密码

	var search = 'select * from user where username= "'+username+'" and password="'+password+'"';
	var searchResult = "";
 

	mysql.client.query(search, function (err,result) {
		if (err) throw err;
    	console.log('查询结果为: ', result," " ,result.length);
    	if(result.length == 0){
    		searchResult = "fail";
    	}else{
    		searchResult = "success";
    	}
    		//console.log("查询结束");
	})
	console.log(searchResult);
	return searchResult;
	
}
```

上面的代码是服务器处理登录的部分，这种写法存在一些问题，由于数据库查询是异步操作，因此打印和返回的searchResult都为空，query语句还没执行完下面的语句已经开始执行。

解决这个问题的方法就是回调大法了。