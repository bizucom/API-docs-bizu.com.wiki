# 通用规则
1.  签名：
请求参数按照字典排序，然后以keyvalue的形式拼接成字符串string，最后sign=MD5(string+secretKey)。注意：如果请求参数中value为NULL的
情况，则在拼接字符串时不计入签名字符串。
例如：
参数如下：
* 
`{
country = 86;
mobile = 15882133579;
password = 654321zz;
time = 1516007245;`<br/>`
}`
拼接完成后：
`string = country86mobile15882133579password654321zztime1516007278`
`sign=MD5(string+secretKey)`

2、post请求参数采用表单格式提交数据
`content-type:application/x-www-form-urlencoded`

