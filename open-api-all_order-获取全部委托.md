## /open/api/all_order (get)：已成交和已取消
* 参数：`symbol ` &nbsp;&nbsp;&nbsp;填写类型:`必填 `&nbsp;&nbsp;&nbsp;说明：`市场标记，btcusdt，详情看下面`
* 参数：`pageSize ` &nbsp;&nbsp;&nbsp;填写类型:`选填 `&nbsp;&nbsp;&nbsp;说明：`页面大小`
* 参数：`page` &nbsp;&nbsp;&nbsp;填写类型:`选填 `&nbsp;&nbsp;&nbsp;说明：`页码`
* 参数：`api_key` &nbsp;&nbsp;&nbsp;填写类型:`必填 `&nbsp;&nbsp;&nbsp;说明：`api_key`
* 参数：`time ` &nbsp;&nbsp;&nbsp;填写类型:`必填 `&nbsp;&nbsp;&nbsp;说明：`时间戳`
* 参数：`sign` &nbsp;&nbsp;&nbsp;填写类型:`必填 `&nbsp;&nbsp;&nbsp;说明：`签名`

## 返回
* 字段`code`实例`0`解释`无`
* 字段`msg`实例``suc``解释`code>0失败`
* 字段`data`实例`如下` 
`<br/>`
`
{ `<br/>`
 "count":10,  `<br/>`
 "orderList":[   `<br/>`
 {   `<br/>`
 "side":"BUY",   `<br/>`
 "total_price":"0.10000000",   `<br/>`
 "created_at":1510993841000,    `<br/>`
 "avg_price":"0.10000000",   `<br/>`
 "countCoin":"btc",   `<br/>`
 "source":1,   `<br/>`
 "type":1,    `<br/>`
 "side_msg":"买入",   `<br/>`
 "volume":"1.000",    `<br/>`
 "price":"0.10000000",    `<br/>`
 "source_msg":"WEB",    `<br/>`
 "status_msg":"完全成交",    `<br/>`
 "deal_volume":"1.00000000",   `<br/>`
 "id":424,    `<br/>`
 "remain_volume":"0.00000000",   `<br/>`
 "baseCoin":"eth",   `<br/>`
 "tradeList":[   `<br/>`
 {   `<br/>`
 "volume":"1.000",   `<br/>`
 "feeCoin":"YLB",    `<br/>`
 "price":"0.10000000",   `<br/>`
 "fee":"0.16431104",   `<br/>`
 "ctime":1510996571195,    `<br/>`
 "deal_price":"0.10000000",    `<br/>`
 "id":306,   `<br/>`
 "type":"买入"    `<br/>`
 }   `<br/>`
 ],    `<br/>`
 "status":2    `<br/>`
 },   `<br/>`
 {    `<br/>`
 "side":"SELL",    `<br/>`
 "total_price":"0.09900000",    `<br/>`
 "created_at":1510993715000,    `<br/>`
 "avg_price":"0.10000000",    `<br/>`
 "countCoin":"btc",   `<br/>`
 "source":1,    `<br/>`
 "type":1,    `<br/>`
 "side_msg":"卖出",    `<br/>`
 "volume":"1.000",    `<br/>`
 "price":"0.09900000",    `<br/>`
 "source_msg":"WEB",   `<br/>`
 "status_msg":"完全成交",    `<br/>`
 "deal_volume":"1.00000000",   `<br/>`
 "id":423,   `<br/>`
 "remain_volume":"0.00000000",   `<br/>`
"baseCoin":"eth",   `<br/>`
 "tradeList":[   `<br/>`
 {    `<br/>`
 "volume":"1.000",    `<br/>`
 "feeCoin":"YLB",   `<br/>`
 "price":"0.10000000",   `<br/>`
 "fee":"0.16597075",   `<br/>`
 "ctime":1510993723973,   `<br/>`
 "deal_price":"0.10000000",   `<br/>`
 "id":261,   `<br/>`
 "type":"卖出"    `<br/>`
 }   `<br/>`
 ],   `<br/>`
 "status":2   `<br/>`
                }    `<br/>`
        ]    `<br/>`
 }    `<br/>`
`


## 虚拟币编号 
* 虚拟币编号：btc ；xxx-cny： btccny ；  xxx-btc：---；  xxx-usdt ： btcusdt
* 虚拟币编号：eth ；xxx-cny： ethcny ；  xxx-btc：ethbtc；  xxx-usdt ： ethusdt    


