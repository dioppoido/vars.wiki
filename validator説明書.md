# 概要
文字列のチェックとエスケープ処理を行えるモジュールです。

***


# 導入方法
package.jsonが入っているディレクトリでインストールします（現在では/vars/web/vars-server内）

```
$ cd /vars/web/vars-server    
$ npm install
```

***

#コード例

```
var express = require('express');  
var router = express.Router();  
var validator = require('validator');  //validatorモジュール宣言

/* GET home page. */  
router.get('/', function(req, res, next) {  
    var testtext='&lt;h1&gt;テストテキストです！&lt;&#x2F;h1&gt;'  
    var sanitext=validator.escape(testtext);                 //エスケープ処理
    console.log(sanitext);  
    res.send(sanitext);  

});  

module.exports = router;
```

***
#リンク

[npm validator](https://www.npmjs.com/package/validator)

