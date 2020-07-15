请求参数：

订单：

序号|名称|类型|示例|是否必须|更多限制|描述
-|-|-|-|-|-|-
1|outOrderNo|string|P514355981022494691|是|最多50位(isTruePay为true时，订单号必须与支付单里一致)|客户订单号
2|recipient|string|朱小明|是||收货人
3|mobile|string|18855558888|是||联系方式
4|province|string|安徽省|是||收货省份
5|city|string|合肥市|是||收货城市
6|county|string|庐阳区|是||收货区县
7|address|string|XX大街1号|是||详细地址
8|IDCard|string|21100xxxx945|是||身份证
9|freight|float|10.02|否|最多两位小数|运费
10|discount|float|10.02|否|最多两位小数|优惠金额
11|totalAmount|float|200.00|是|最多两位小数|供货总金额
12|isTruePay|bool|true|否||是否真实支付
13|isHasTax|bool|true|否||商品支付单价是否含税，isTruePay为true时，此字段必选
14|goodsAmount|float|260.00|否|最多两位小数，isTruePay为true时，此字段必选|支付的商品金额
15|payAmount|float|260.00|否|最多两位小数，isTruePay为true时，此字段必选|用户支付金额
16|taxFee|float|26.0|否|最多两位小数，isTruePay为true时，此字段必选，不可以为0|订单税费
17|payWay|string|微信|否|isTruePay为true时，此字段必选|支付方式
18|payCode|string|4200xxx162500|否|isTruePay为true时，此字段必选|支付单号
19|payTime|date|2018-01-01 12:01:01|否|isTruePay为true时，此字段必选|支付时间
20|shopPlatformCode|string|xxx|否|isTruePay为true时，此字段必选|电商平台编码
21|shopPlatformName|string|xxx|否|isTruePay为true时，此字段必选|电商平台名称
22|payerName|string|xxx|否|isTruePay为true时，此字段必选|支付人名称
23|orderTime|date|2018-01-01 12:01:01|是||订单时间
24|remark|string||否||备注
25|goods|array||是||订单商品

goods：

序号|名称|类型|示例|是否必须|更多限制|描述
-|-|-|-|-|-|-
1|outSku|string|ZM100001|是||供应商商品sku
2|outQuantity|int|2|是||数量
3|outPrice|float|100.00|是|最多两位小数|供应商供货价格
4|payPrice|float|130.00|否|最多两位小数，isTruePay为true时，此字段必选|申报单价
5|taxFee|float|26.00|否|最多两位小数，isTruePay为true时，此字段必选，不可以为0，如果isHasTax为true时，可以为0|该商品总税费（如，购买该sku数量为2，已经乘了数量）

响应参数：

序号|名称|类型|示例|是否必须|描述
-|-|-|-|-|-
1|code|string|00000|是|返回码
2|message|string|创建订单成功|是|返回信息
3|data|array||否|返回数据

请求示例：

```json
{
    "outOrderNo": "P514355981022494691",
    "recipient": "朱小明",
    "mobile": "18855558888",
    "province": "安徽省",
    "city": "合肥市",
    "county": "庐阳区",
    "address": "XX大街1号",
    "IDCard": "211003199409070945",
    "freight": 10.02,
    "discount": 10.02,
    "totalAmount": 200.00,
    "isTruePay":true,
    "isHasTax":false,
    "payWay": "微信",
    "payCode": "420000000xxx162500",
    "payAmount":260.00,
    "goodsAmount":260.00,
    "taxFee":26.0,
    "payTime": "2018-01-01 12:01:01",
    "shopPlatformCode": "xxx",
    "shopPlatformName": "xxx",
    "payerName":"xxx",
    "orderTime": "2018-01-01 12:01:01",
    "remark": "备注",
    " goods ": [
        {
            "outSku": "ZM100001",
            "outQuantity": 2,
            "outPrice": 100.00,
            "payPrice":130.00,
            "taxFee":26
        }
    ]
}
```

响应示例：

```json
{
    "code": "00000",
    "message": "创建订单成功",
    "data": []
}
```

支付方式：

序号|名称
-|-
1|支付宝
2|微信
3|易宝
4|联动
5|商盟
6|通联
7|银商务