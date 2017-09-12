### Node.Js异步和回调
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

想了好多办法，一直没有好的解决方案。最后我直接将response也传入，这样就能直接对response写入而不用等所有结果都执行。
```
function login (query,response) {

	var username = querystring.parse(query).username; //获取用户名
	var password = querystring.parse(query).password; //获取密码

	var search = 'select * from user where uname= "'+username+'" and psd="'+password+'"';
	var get_result = function (callback) {
		mysql.client.query(search, function (err,result) {
			if (err) throw err;
    		callback(result);
		});
	}

	var searchResult = get_result(function (data) {
		if (data.length ==0 ) {
			response.write("fail");
			response.end();
		}else{
			response.write("success");
			response.end();
		}
	})
	
}
```

但其实这并没有解决同步问题。而有的时候非要用到同步，最终我的解决方案是第三方库`async`。使用`async`的`waterfall`方法实现注册逻辑。
```
function register (query,response) {
	var username = querystring.parse(query).username;
	var password = querystring.parse(query).password;

	var searchSQL = 'select * from user where uname = "'+username+'"';
	var insertSQL = 'insert into `user` (`uname`,`psd`) values ("'+username+'","'+password+'")';

	//console.log('register');

	//使用async第三方库进行同步操作
	/**
	* 逻辑为：
	* 先进行查询操作，如果用户名已经存在，那么发送给插入操作的值为notContinue
	* 那么插入操作不执行
	* 如果用户名不存在，那个进行发送给插入操作的值为Continue，进行插入操作
	*/
	async.waterfall([
		function(callback){
			console.log('search start...');
			mysql.client.query(searchSQL,function (err,result){
				if (err) {
					console.log('err: register search sql');
					response.end('server error');
				}
				if(result.length == 1){
					//用户已存在的情况，发送给下一个函数为notContinue
					response.end("username exist");
					callback(null,'notContinue');
				}else{
					callback(null,'Continue');
				}
			});
			console.log('finish!!!');
			//callback(null,'search finish');
		},

		//arg1为上一个callback发送的数据
		function(arg1,callback){
			console.log('insert start...ifContinue = '+arg1);
			if(arg1 == "Continue"){
				mysql.client.query(insertSQL,function (err,result) {
					if (err){
						//throw err;
						console.log('err:register insert sql');
						response.end('server error');
					}
					response.end("success");
					callback(null,'insert finish');
				});
				//callback(null,'insert finish');
			}else{
				callback(null,'insert jump');
			}
		}],function(error,result){
			console.log(result);
	})
}
```