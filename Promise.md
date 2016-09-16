# Promise構文マニュアル

## Promiseとは
非同期処理のNode.jsでreturnのような機能を実現する構文  
コールバック関数の実行を待ってから次の命令を実行可能にする


---
以下のプログラムでは、method1でコールバックが発生しているが、コールバックの終了を待たずにお構い無くmethod2が実行されてしまう

```
const method1 = function(){
  // 1秒待つ
  setTimeout(function() {
    console.log('1');
  }, 1000);
};

const method2 = function(){
  console.log('2');
};

//実行
method1();
method2();
```

結果
```
2
1
```

---

これをPromise構文を使用して順番に実行されるようにする

```
const method1 = function(){
  return new Promise(function(resolve, reject){
    // 1秒待つ
    setTimeout(function() {
      console.log('1');
      resolve();
    }, 1000);
  });
};

const method2 = function(){
  console.log('2');
};

//実行
method1().then(function(){
  method2();
});
```

結果

```
1
2
```

---

java等のように `return('abc')` という風に値を受け渡したい場合は `resolve('abc')` と記述すれば良い

```
const method1 = function(){
  return new Promise(function(resolve, reject){
    // 1秒待つ
    setTimeout(function() {
      console.log('1');
      resolve('abc');
    }, 1000);
  });
};

const method2 = function(){
  console.log('2');
};

// 実行
method1().then(function(arg){
  method2();
  console.log(arg);
});
```

結果

```
1
2
abc
```

---

jsonを使用して複数の値を受け渡すこともできる  
jsonでメソッドを受け渡し実行することもできる  
`console.log()` でjsonを指定するとjsonの内容を全て出力する

```
const method = function(){
  return new Promise(function(resolve, reject){
    // 1秒待つ
    setTimeout(function() {
      const json = {
        name: 'DOI',
        age: 22,
        say: function(word){
          console.log(word);
        }
      };
      resolve(json);
    }, 1000);
  });
};

// 実行
method().then(function(json){
  console.log(json);
  console.log(json.name);
  json.say('hello');
});
```

結果

```
{ name: 'DOI', age: 21, say: [Function] }
DOI
hello
```
