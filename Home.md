# 通用规则
1.  签名：
请求参数按照字典排序，然后以keyvalue的形式拼接成字符串string，最后sign=MD5(string+secretKey)。注意：如果请求参数中value为NULL的
情况，则在拼接字符串时不计入签名字符串。
例如：
参数如下：
<br/>
`{
country = 86;`<br/>`
mobile = 15882133579;`<br/>`
password = 654321zz;`<br/>`
time = 1516007245;`<br/>`
}` <br/>
拼接完成后：<br/>
`string = country86mobile15882133579password654321zztime1516007278`
<br/>
`sign=MD5(string+secretKey)`

2、post请求参数采用表单格式提交数据 <br>
`content-type:application/x-www-form-urlencoded` ``<br/>``
3、post请求参数采用表单格式提交数据 <br/>
`content-type:application/x-www-form-urlencoded` 
<br/>
4、错误码 <br/>
错误码 `0`说明`成功`备注``  ``<br>``
错误码`5` 说明 `下单失败` 备注 ``<br>``
错误码`6`说明`数量小于最小值`备注 ``<br>``
错误码`7`说明`数量大于最小值`备注 ``<br>``
错误码`8`说明`订单取消失败`备注 ``<br/>``
错误码`9`说明`交易被冻结`备注 ``<br>``
错误码`13`说明`对不起，程序出现系统错误，请和网站管理员联系`备注 ``<br/>``
错误码`19`说明`可用余额不足`备注 ``<br/>``
错误码`22`说明`订单不存在`备注 ``<br/>``
错误码`23`说明`缺少交易数量参数`备注 ``<br/>``
错误码`24`说明`缺少交易价格参数` 备注 ``<br/'>``
错误码`100001` 说明`系统异常` 备注 ``<br/>``
错误码 `100002` 说明`系统升级` 备注 ``<br/>``
错误码`100004` 说明`请求参数不合法` 备注 ``<br/>``
错误码`100005` 说明`参数签名错误` 备注 ``<br/>``
错误码`100007` 说明`非法IP` 备注 ``<br/>``
错误码`110002` 说明`未知的货币代号`备注 ``<br/>``
错误码`110003` 说明`资金密码错误` 备注 ``<br/>``
错误码`110004`说明`提现被冻结` 备注 ``<br/>``
错误码`110005` 说明`可用余额不足`备注 ``<br/>``
错误码`110020`说明`用户名不存在`备注 ``<br/>``
错误码`110023 `说明`手机号已注册` 备注 ``<br/>``
错误码`110024`说明`邮箱已注册`备注 ``<br/>``
错误码`110025`说明`帐户被后台管理员锁定`备注 ``<br/>``
错误码`110032` 说明`该用户无权限进行此操作`备注 ``<br/>``
错误码`110033 ` 说明`充值失败` 备注 ``<br/>``
错误码`110034` 说明`提现失败`备注 ``<br>``

* [/open/api/all_order-获取全部委托](https://github.com/bizukex/API-docs/wiki/-open-api-all_order-%E8%8E%B7%E5%8F%96%E5%85%A8%E9%83%A8%E5%A7%94%E6%89%98)
* [/open/api/all_trade-获取全部成交记录](111)
* [/open/api/cancel_order-取消委托单](111)
* [/open/api/common/symbols 查询系统支持的所有交易对及精度](111)
* [/open/api/create_order-创建订单](111)
* [/open/api/get_records 获取K线数据](1111)
* [/open/api/get_ticker 获取当前行情](111)
* [/open/api/get_trades 获取行情成交记录](1111·)
* [/open/api/market_dept 查询买卖盘深度](1111)
* [/open/api/market-获取各个币对的最新成交价](111)
* [/open/api/new_order-获取当前委托](1111)
* [/open/api/order_info-获取订单详情](1111)
* [/open/api/user/account-资产余额](111)
* [hanxun api（暂定方案，有异议请及时沟通修改）The tentative plan, if there is any objection, please communicate in time](1111)
* [sanweidu特殊接口（需要超管权限）](1111)