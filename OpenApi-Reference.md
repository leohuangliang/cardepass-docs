# 卡系统API文档 v1

cardepass.com 卡系统OpenAPI接口文档

Base URLs:

* 测试环境: https://test.cardepass.com/openapi
* 生产环境: https://cardepass.com/openapi

## 目录

- [认证方式](#认证方式)
- [Token管理](#token管理)
  - [POST 获取访问令牌](#post-获取访问令牌)
  - [GET 健康检查](#get-健康检查)
- [产品管理](#产品管理)
  - [GET 查询客户可用产品列表](#get-查询客户可用产品列表)
- [卡片管理](#卡片管理)
  - [GET 查询卡信息](#get-查询卡信息)

- [标准模式订单管理](#标准模式订单管理)
  - [POST 【标准模式】开卡申请](#post-标准模式开卡申请)
  - [POST 【标准模式】卡充值](#post-标准模式卡充值)
  - [POST 【标准模式】卡冻结](#post-标准模式卡冻结)
  - [POST 【标准模式】卡解冻](#post-标准模式卡解冻)
  - [POST 【标准模式】销卡](#post-标准模式销卡)
  - [POST 【标准模式】卡余额转出](#post-标准模式卡余额转出)
  - [GET 标准模式类型的订单查询](#get-标准模式类型的订单查询)
- [共享余额模式订单管理](#共享余额模式订单管理)
  - [POST 【共享余额模式】开卡申请](#post-共享余额模式开卡申请)
  - [POST 【共享余额模式】修改限额](#post-共享余额模式修改限额)
  - [POST 【共享余额模式】冻结卡](#post-共享余额模式冻结卡)
  - [POST 【共享余额模式】解冻卡](#post-共享余额模式解冻卡)
  - [POST 【共享余额模式】销卡](#post-共享余额模式销卡)
  - [GET 【共享余额模式】订单查询](#get-共享余额模式订单查询)
- [客户账户管理](#客户账户管理)
  - [GET 获取客户资金账户余额信息](#get-获取客户资金账户余额信息)
  - [GET 分页查询卡资金明细](#get-分页查询卡资金明细)
  - [GET 分页查询客户账户资金明细](#get-分页查询客户账户资金明细)
- [交易管理](#交易管理)
  - [GET 查询交易流水（分页）](#get-查询交易流水分页)
- [Webhook 消息管理](#webhook-消息管理)
  - [GET 查询 Webhook 消息（分页）](#get-查询-webhook-消息分页)
  - [POST 重发 Webhook 消息](#post-重发-webhook-消息)
- [错误码说明](#错误码说明)
- [最佳实践](#最佳实践)
- [版本历史](#版本历史)

---

## 认证方式

- HTTP认证，使用Bearer Token
- 需要先通过OAuth2获取访问令牌

---

## Token管理

### POST 获取访问令牌

**接口地址：** POST /connect/token

**功能描述：** 获取API访问令牌，用于后续所有API调用的身份验证

#### 请求参数

| 参数名称          | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                              |
|---------------|--------|--------|------|-------|-----------------------------------|
| Content-Type  | header | string | 是    | 内容类型  | application/x-www-form-urlencoded |
| grant_type    | body   | string | 是    | 授权类型  | 固定值：client_credentials            |
| client_id     | body   | string | 是    | 客户端ID | 客户端标识，需向cardepass申请               |
| client_secret | body   | string | 是    | 客户端密钥 | 客户端密钥，需向cardepass申请               |
| scope         | body   | string | 是    | 权限范围  | 固定值：openapi                       |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=your_client_id&client_secret=your_client_secret&scope=openapi"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000"
}
```

#### 响应参数说明

| 参数名称         | 参数类型    | 中文名称 | 参数描述                 |
|--------------|---------|------|----------------------|
| access_token | string  | 访问令牌 | 后续API调用需要的访问令牌       |
| expires_in   | integer | 过期时间 | 令牌有效期（秒），默认3600秒=1小时 |
| token_type   | string  | 令牌类型 | 固定返回"Bearer"         |
| scope        | string  | 权限范围 | 令牌权限范围               |



#### 状态码说明

| 状态码 | 错误码 | 说明   | 解决方案     |
|-----|------|------|----------|
| 200 | - | 成功   | 请求处理成功   |
| 401 | - | 未授权  | 重新获取访问令牌 |
| 403 | - | 禁止访问 | 检查权限设置   |

### GET 健康检查

**接口地址：** GET /v1/ping

**功能描述：** 检查API服务状态和连接有效性

#### 请求参数

| 参数名称          | 参数位置   | 参数类型   | 是否必填 | 中文名称 | 参数描述                  |
|---------------|--------|--------|------|------|-----------------------|
| Authorization | header | string | 是    | 授权头  | Bearer {access_token} |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/ping" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "errorMessage": "Success"
}
```

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 400 | 参数错误 | 检查请求参数是否正确 |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |
| 500 | 系统错误 | 联系技术支持   |

---

## 产品管理

### GET 查询客户可用产品列表

**接口地址：** GET /v1/products

**功能描述：** 查询客户可用产品列表

#### 请求参数

| 参数名称          | 参数位置   | 参数类型   | 是否必填 | 中文名称 | 参数描述                  |
|---------------|--------|--------|------|------|-----------------------|
| Authorization | header | string | 是    | 授权头  | Bearer {access_token} |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/products" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": [
    {
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardModels": ["Standard", "ShareBalance"],
      "cardCurrency": ["USD", "EUR", "GBP"],
      "description": "美元虚拟卡产品，支持标准模式和共享余额模式",
      "cardBinConfigs": [
        {
          "cardModel": "Standard",
          "currency": "USD",
          "cardBin": "504232",
          "minPreTopUpAmount": 10.0,
          "minTopUpAmount": 1.0,
          "openCardAmountPrecision": "DecimalAllowed",
          "openCardAmountPrecisionDescription": "支持小数（最多2位小数）",
          "topUpAmountPrecision": "DecimalAllowed",
          "topUpAmountPrecisionDescription": "支持小数（最多2位小数）",
          "permissions": {
            "allowOpenCard": true,
            "allowTopUpCard": true,
            "allowBlockCard": true,
            "allowUnBlockCard": true,
            "allowCancelCard": true,
            "allowWithdraw": false,
            "allowUpdateLimit": false
          }
        },
        {
          "cardModel": "ShareBalance",
          "currency": "USD",
          "cardBin": "504233",
          "minPreTopUpAmount": null,
          "minTopUpAmount": null,
          "openCardAmountPrecision": "DecimalAllowed",
          "openCardAmountPrecisionDescription": "支持小数（最多2位小数）",
          "topUpAmountPrecision": "DecimalAllowed",
          "topUpAmountPrecisionDescription": "支持小数（最多2位小数）",
          "permissions": {
            "allowOpenCard": true,
            "allowTopUpCard": false,
            "allowBlockCard": true,
            "allowUnBlockCard": true,
            "allowCancelCard": true,
            "allowWithdraw": false,
            "allowUpdateLimit": true
          }
        }
      ]
    }
  ]
}
```

#### 响应参数说明

| 参数名称                                    | 参数类型          | 中文名称        | 参数描述                                                    |
|-----------------------------------------|---------------|-------------|-------------------------------------------------------|
| responseId                              | string        | 响应ID        | 响应Id，需调用方保存，用于排查调用遇到的问题                               |
| hasError                                | boolean       | 是否有错误       | 是否有错误发生                                               |
| errorCode                               | string        | 错误码         | 错误代码                                                  |
| errorMessage                            | string        | 错误信息        | 错误信息                                                  |
| data                                    | array         | 数据          | 产品组信息列表                                               |
| ├─ productCode                          | string        | 产品编码        | 产品编号 (必填)                                             |
| ├─ productName                          | string        | 产品名称        | 产品名称 (必填)                                             |
| ├─ cardModels                           | array[string] | 支持的卡模式列表    | 支持的卡模式列表，可选值：Standard(标准模式), ShareBalance(共享余额模式) (必填) |
| ├─ cardCurrency                         | array[string] | 支持的结算币种列表   | 支持的结算币种列表，如：USD, EUR, GBP, CNY等 (必填)                  |
| ├─ description                          | string        | 产品介绍        | 产品介绍 (可选)                                             |
| └─ cardBinConfigs                       | array[object] | 卡BIN配置列表    | 卡片操作配置信息列表 (必填)                                       |
| ├─ cardModel                         | string        | 卡模式         | 卡模式：Standard或ShareBalance                             |
| ├─ currency                          | string        | 卡币种         | 卡片结算币种                                                |
| ├─ cardBin                           | string        | 卡BIN         | 卡片BIN号码                                               |
| ├─ minPreTopUpAmount                 | decimal       | 最小预充值金额     | 开卡时最小预充值金额（共享余额模式为null）                            |
| ├─ minTopUpAmount                    | decimal       | 最小充值金额      | 单次最小充值金额（共享余额模式为null）                              |
| ├─ openCardAmountPrecision           | string        | 开卡金额精度类型    | 开卡金额精度类型：IntegerOnly或DecimalAllowed                   |
| ├─ openCardAmountPrecisionDescription | string        | 开卡金额精度描述    | 开卡金额精度类型的中文描述                                         |
| ├─ topUpAmountPrecision              | string        | 充值金额精度类型    | 充值金额精度类型：IntegerOnly或DecimalAllowed                   |
| ├─ topUpAmountPrecisionDescription   | string        | 充值金额精度描述    | 充值金额精度类型的中文描述                                         |
| └─ permissions                       | object        | 权限配置        | 详细的卡片操作权限配置                                           |
| 　├─ allowOpenCard                  | boolean       | 是否允许开卡      | 是否允许开卡操作                                              |
| 　├─ allowTopUpCard                 | boolean       | 是否允许充值      | 是否允许充值操作                                              |
| 　├─ allowBlockCard                 | boolean       | 是否允许冻结      | 是否允许冻结操作                                              |
| 　├─ allowUnBlockCard               | boolean       | 是否允许解冻      | 是否允许解冻操作                                              |
| 　├─ allowCancelCard                | boolean       | 是否允许销卡      | 是否允许销卡操作                                              |
| 　└─ allowWithdraw                  | boolean       | 是否允许余额提取    | 是否允许余额提取操作                                            |

#### 枚举值说明

**CardModel (卡模式):**
- `Standard`: 标准模式
- `ShareBalance`: 共享余额模式

**Currency (常用币种):**
- `USD`: 美元
- `EUR`: 欧元
- `GBP`: 英镑
- `CNY`: 人民币
- `HKD`: 港币
- `JPY`: 日元
- `SGD`: 新加坡元
- `AUD`: 澳元
- `CAD`: 加拿大元

**AmountPrecisionType (金额精度类型):**
- `IntegerOnly`: 仅支持整数
- `DecimalAllowed`: 支持小数（最多2位小数）

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

## 卡片管理

### GET 查询卡信息

**接口地址：** GET /v1/cards/{cardId}

**功能描述：** 查询卡信息

#### 请求参数

| 参数名称          | 参数位置   | 参数类型   | 是否必填 | 中文名称 | 参数描述                  |
|---------------|--------|--------|------|------|-----------------------|
| Authorization | header | string | 是    | 授权头  | Bearer {access_token} |
| cardId        | path   | string | 是    | 卡ID  | 卡ID                   |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/cards/CARD123456" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "查询成功",
  "data": {
    "cardId": "CARD123456",
    "cardModel": "Standard",
    "productCode": "PROD001",
    "cardNumber": "5042321234565678",
    "cvv": "123",
    "expirationMMYY": "12/26",
    "cardCurrency": "USD",
    "alias": "我的美元卡",
    "balanceAmount": 1250.5,
    "status": "Active",
    "maxAuthAmount": 500.0,
    "usedCreditAmount": 1200.0,
    "maxCreditAmount": 10000.0,
    "cardOrganization": "Mastercard",
    "applyTime": "2025-01-10T08:00:00Z",
    "mccWhitelist": ["0742", "3000", "5411"],
    "mccWhitelistVersion": 1,
    "permissions": {
      "allowOpenCard": true,
      "allowTopUpCard": true,
      "allowBlockCard": true,
      "allowUnBlockCard": true,
      "allowCancelCard": true,
      "allowWithdraw": true
    }
  }
}
```

#### 卡冻结订单查询响应示例 (orderType=CardBlock)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115004",
    "cardId": "CARD123456",
    "blockReason": "用户申请冻结",
    "status": "Completed",
    "orderType": "CardBlock",
    "createdOn": "2025-01-15T17:00:00Z",
    "modifiedOn": "2025-01-15T17:01:00Z",
    "completedOn": "2025-01-15T17:01:00Z",
    "customerOrderNo": "CUST20250115004"
  }
}
```

#### 卡解冻订单查询响应示例 (orderType=CardUnblock)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115005",
    "cardId": "CARD123456",
    "unblockReason": "用户申请解冻",
    "status": "Completed",
    "orderType": "CardUnblock",
    "createdOn": "2025-01-15T18:00:00Z",
    "modifiedOn": "2025-01-15T18:01:00Z",
    "completedOn": "2025-01-15T18:01:00Z",
    "customerOrderNo": "CUST20250115005"
  }
}
```

#### 销卡订单查询响应示例 (orderType=CardCancel)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115006",
    "cardId": "CARD123456",
    "cancelReason": "用户申请销卡",
    "refundAmount": 150.00,
    "status": "Completed",
    "orderType": "CardCancel",
    "createdOn": "2025-01-15T19:00:00Z",
    "modifiedOn": "2025-01-15T19:05:00Z",
    "completedOn": "2025-01-15T19:05:00Z",
    "customerOrderNo": "CUST20250115006"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称  | 参数描述                                          |
|---------------------|----------|-------|-----------------------------------------------|
| responseId          | string   | 响应ID  | 响应Id，需调用方保存，用于排查调用遇到的问题                       |
| hasError            | boolean  | 是否有错误 | 是否有错误发生                                       |
| errorCode           | string   | 错误码   | 错误代码                                          |
| errorMessage        | string   | 错误信息  | 错误信息                                          |
| data                | object   | 数据    | 卡片详细信息                                        |
| ├─ cardId           | string   | 卡ID   | 卡片唯一标识                                        |
| ├─ cardModel        | string   | 卡模式   | Standard=标准模式, ShareBalance=共享余额模式            |
| ├─ productCode      | string   | 产品编码  | 产品编码                                          |
| ├─ cardNumber       | string   | 卡号    | 完整卡号（16位）                                     |
| ├─ cvv              | string   | CVV   | 卡片安全码                                         |
| ├─ expirationMMYY   | string   | 过期时间  | 卡片过期时间，格式：MM/YY                               |
| ├─ cardCurrency     | string   | 卡币种   | 卡片结算币种（如：USD、EUR、GBP等）                        |
| ├─ alias            | string   | 卡别名   | 卡片别名（用户自定义名称）                                 |
| └─ balanceAmount    | decimal  | 可用余额  | 当前可用余额                                        |
| └─ status           | string   | 卡状态   | Active=活跃, Blocked=冻结, Cancel=注销, Expired=已过期 |
| └─ maxAuthAmount    | decimal  | 单笔限额  | 共享余额模式：单笔交易限额                                  |
| └─ usedCreditAmount | decimal  | 已消费额度 | 共享余额模式：已使用的信用额度                                 |
| └─ maxCreditAmount  | decimal  | 总额度上限 | 共享余额模式：单卡消费总额度                                  |
| └─ cardOrganization | string   | 卡组织   | 卡组织（Mastercard/VISA等）                         |
| └─ applyTime        | DateTime | 申请时间  | 卡片申请时间                                        |
| └─ mccWhitelist     | string[] | MCC白名单 | 当前已生效的商户类别码数组（四位字符串，保留前导零）；未应用时为 null |
| └─ mccWhitelistVersion | integer | MCC白名单版本 | 当前已生效的白名单版本号；未应用时为 null |
| └─ permissions      | object   | 操作权限  | 卡片操作权限信息                                      |
| &emsp;&emsp;├─ allowOpenCard    | boolean  | 允许开卡  | 是否允许开卡操作                                      |
| &emsp;&emsp;├─ allowTopUpCard   | boolean  | 允许充值  | 是否允许充值操作                                      |
| &emsp;&emsp;├─ allowBlockCard   | boolean  | 允许冻结  | 是否允许冻结操作                                      |
| &emsp;&emsp;├─ allowUnBlockCard | boolean  | 允许解冻  | 是否允许解冻操作                                      |
| &emsp;&emsp;├─ allowCancelCard  | boolean  | 允许销卡  | 是否允许销卡操作                                      |
| &emsp;&emsp;├─ allowWithdraw    | boolean  | 允许提取  | 是否允许余额提取操作                                    |
| &emsp;&emsp;└─ allowUpdateLimit | boolean  | 允许修改限额 | 是否允许修改限额操作                                    |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---



## 标准模式订单管理

### POST 【标准模式】开卡申请

**接口地址：** POST /v1/orders/standard/apply

**功能描述：** 【标准模式】开卡申请

#### 请求参数

| 参数名称            | 参数位置   | 参数类型    | 是否必填 | 中文名称      | 参数描述                  |
|-----------------|--------|---------|------|-----------|-----------------------|
| Authorization   | header | string  | 是    | 授权头       | Bearer {access_token} |
| Content-Type    | header | string  | 是    | 内容类型      | application/json      |
| productCode     | body   | string  | 是    | 产品编码      | 卡产品编码                 |
| cardCurrency    | body   | string  | 是    | 支持的结算币种列表 | 币种                    |
| topUpAmount     | body   | decimal | 是    | 充值金额      | 开卡金额                  |
| cardAlias       | body   | string  | 否    | 卡别名       | 卡别名                   |
| customerOrderNo | body   | string  | 否    | 商户订单号     | 商户请求订单号（确保唯一性） (可选)   |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/apply" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "productCode": "PROD001",
        "cardCurrency": "USD",
        "topUpAmount": 100.0,
        "cardAlias": "我的美元卡",
        "customerOrderNo": "ORD20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "开卡成功",
  "data": {
    "orderNo": "ORD12345678",
    "productInfo": {
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardModel": "Standard",
      "cardCurrency": "USD"
    },
    "totalTopUpAmount": 100.0,
    "totalFee": 5.0,
    "totalPayAmount": 105.0,
    "totalCardCount": 1,
    "totalOpened": 1,
    "orderLines": [
      {
        "orderLineNo": 1,
        "topUpAmount": 100.0,
        "quantity": 1,
        "feeItems": [
          {
            "feeType": "OpenCardFee",
            "amount": 5.0,
            "currency": "USD"
          }
        ]
      }
    ],
    "cardInfos": [
      {
        "cardId": "CARD123456",
        "productCode": "PROD001",
        "productName": "美元虚拟卡",
        "cardCurrency": "USD",
        "maskCardNumber": "504232***4234",
        "cardModel": "Standard"
      }
    ],
    "status": "Completed",
    "payMessage": "支付成功",
    "orderType": "ApplyCard",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:30Z",
    "paidOn": "2025-01-15T10:00:15Z",
    "completedOn": "2025-01-15T10:00:30Z",
    "customerOrderNo": "ORD20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型          | 中文名称      | 参数描述                               |
|---------------------|---------------|-----------|------------------------------------|
| responseId          | string        | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题            |
| hasError            | boolean       | 是否有错误     | 是否有错误发生                            |
| errorCode           | string        | 错误码       | 错误代码                               |
| errorMessage        | string        | 错误信息      | 错误信息                               |
| data                | object        | 数据        |                                    |
| ├─ orderNo          | string        | 订单编号      | 订单编号 (必填)                          |
| ├─ productInfo      | object        | 产品信息      |                                    |
| 　├─ productCode    | string        | 产品编码      | 产品编码 (必填)                          |
| 　├─ productName    | string        | 产品名称      | 产品名称 (必填)                          |
| 　├─ cardModel      | string        | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式 |
| 　└─ cardCurrency   | string        | 支持的结算币种列表 | 卡结算币种                              |
| ├─ totalTopUpAmount | decimal       | 总开卡金额     | 总开卡金额                              |
| ├─ totalFee         | decimal       | 总手续费      | 总手续费                               |
| ├─ totalPayAmount   | decimal       | 总支付金额     | 总支付金额                              |
| ├─ totalCardCount   | integer       | 总卡数       | 总卡数                                |
| ├─ totalOpened      | integer       | 已开卡数      | 已开卡数                               |
| ├─ orderLines       | array[object] | 开卡订单明细    | 开卡订单明细 (可选)                        |
| 　├─ orderLineNo    | integer       | 明细行号      | 订单明细行号                             |
| 　├─ topUpAmount    | decimal       | 充值金额      | 单笔充值金额                             |
| 　├─ quantity       | integer       | 数量        | 开卡数量                               |
| 　└─ feeItems       | array[object] | 费用项列表     | 单张卡的费用项列表                          |
| 　　├─ feeType     | string        | 费用类型      | 费用类型：OpenCardFee(开卡费)、TopUpFee(卡充值手续费)、TransFee(交易手续费)、CancelCardFee(销卡手续费)、AccountTopUpFee(账户充值手续费)、AccountWithdrawFee(账户转出手续费)、CardWithdrawFee(卡余额转出手续费) |
| 　　├─ amount      | decimal       | 费用金额      | 费用金额                               |
| 　　└─ currency    | string        | 币种        | 费用币种                               |
| ├─ cardInfos        | array[object] | 已开卡信息     | 已开卡信息 (可选)                         |
| 　├─ cardId         | string        | 卡ID       | 卡片唯一标识                             |
| 　├─ productCode    | string        | 产品编码      | 产品编码                               |
| 　├─ productName    | string        | 产品名称      | 产品名称                               |
| 　├─ cardCurrency   | string        | 卡币种       | 卡片结算币种                             |
| 　├─ maskCardNumber | string        | 脱敏卡号      | 脱敏卡号，格式：前6位+***+后4位                 |
| 　└─ cardModel      | string        | 卡模式       | 卡模式：Standard(标准模式)、ShareBalance(共享余额模式) |
| └─ status           | string        | 状态        | 订单状态                               |
| └─ payMessage       | string        | 支付信息      | 支付信息 (可选)                          |
| └─ orderType        | string        | 订单类型      | 订单类型                               |
| └─ createdOn        | DateTime      | 创建时间      | 创建时间                               |
| └─ modifiedOn       | DateTime      | 修改时间      | 修改时间                               |
| └─ paidOn           | DateTime      | 支付时间      | 支付时间                               |
| └─ completedOn      | DateTime      | 完成时间      | 完成时间                               |
| └─ customerOrderNo  | string        | 商户订单号     | 商户请求订单号（确保唯一性） (可选)                |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【标准模式】卡充值

**接口地址：** POST /v1/orders/standard/topup

**功能描述：** 【标准模式】卡充值

#### 请求参数

| 参数名称            | 参数位置   | 参数类型    | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|---------|------|-------|-----------------------|
| Authorization   | header | string  | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string  | 是    | 内容类型  | application/json      |
| cardId          | body   | string  | 是    | 卡ID   | 卡ID (必填)              |
| topUpAmount     | body   | decimal | 是    | 充值金额  | 充值金额. （最低充值金额为1）      |
| customerOrderNo | body   | string  | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/topup" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "topUpAmount": 200.0,
        "customerOrderNo": "TOP20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "productInfo": {
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardModel": "Standard",
      "cardCurrency": "USD"
    },
    "totalTopUpAmount": 100.0,
    "totalFee": 5.0,
    "totalPayAmount": 100.0,
    "totalCardCount": 1,
    "totalCompletedCardCount": 1,
    "orderLines": [
      {
        "orderLineNo": "LINE001",
        "cardInfo": {
          "cardId": "CARD123456",
          "productCode": "PROD001",
          "productName": "美元虚拟卡",
          "cardCurrency": "USD",
          "maskCardNumber": "****1234",
          "cardModel": "Standard"
        },
        "topUpAmount": 100.0,
        "feeItems": [
          {
            "feeType": "CardTopUpFee",
            "amount": 5.0,
            "currency": "USD"
          }
        ],
        "isCompleted": true,
        "completedOn": "2025-01-15T10:00:00Z"
      }
    ],
    "status": "Completed",
    "payMessage": "支付成功",
    "orderType": "TopUpCard",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "paidOn": "2025-01-15T10:00:00Z",
    "completedOn": "2025-01-15T10:00:00Z",
    "customerOrderNo": "SB20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                       | 参数类型          | 中文名称      | 参数描述                               |
|----------------------------|---------------|-----------|------------------------------------|
| responseId                 | string        | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题            |
| hasError                   | boolean       | 是否有错误     | 是否有错误发生                            |
| errorCode                  | string        | 错误码       | 错误代码                               |
| errorMessage               | string        | 错误信息      | 错误信息                               |
| data                       | object        | 数据        |                                    |
| ├─ orderNo                 | string        | 订单编号      | 订单编号 (必填)                          |
| ├─ productInfo             | object        | 产品信息      |                                    |
| 　├─ productCode           | string        | 产品编码      | 产品编码 (必填)                          |
| 　├─ productName           | string        | 产品名称      | 产品名称 (必填)                          |
| 　├─ cardModel             | string        | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式 |
| 　└─ cardCurrency          | string        | 支持的结算币种列表 | 卡结算币种                              |
| ├─ totalTopUpAmount        | decimal       | 总开卡金额     | 总充值金额                              |
| ├─ totalFee                | decimal       | 总手续费      | 总手续费                               |
| ├─ totalPayAmount          | decimal       | 总支付金额     | 总支付金额                              |
| ├─ totalCardCount          | integer       | 总卡数       | 总卡数                                |
| ├─ totalCompletedCardCount | integer       | 已充值卡数     | 已充值卡数                              |
| ├─ orderLines              | array[object] | 充值订单明细    | 充值订单明细 (可选)                        |
| 　├─ orderLineNo           | string        | 订单行号      | 订单行号                               |
| 　├─ cardInfo              | object        | 卡信息       | 卡信息                                |
| 　　├─ cardId              | string        | 卡ID        | 卡ID                                 |
| 　　├─ productCode         | string        | 产品编码      | 产品编码                               |
| 　　├─ productName         | string        | 产品名称      | 产品名称                               |
| 　　├─ cardCurrency        | string        | 卡币种       | 卡币种                                |
| 　　├─ maskCardNumber      | string        | 掩码卡号      | 掩码卡号                               |
| 　　└─ cardModel           | string        | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式 |
| 　├─ topUpAmount           | decimal       | 充值金额      | 充值金额                               |
| 　├─ feeItems              | array[object] | 费用项目      | 费用项目列表                             |
| 　　├─ feeType             | string        | 费用类型      | 费用类型枚举值                            |
| 　　├─ amount              | decimal       | 费用金额      | 费用金额                               |
| 　　└─ currency            | string        | 费用币种      | 费用币种                               |
| 　├─ isCompleted           | boolean       | 是否完成      | 是否完成                               |
| 　└─ completedOn           | DateTime      | 完成时间      | 完成时间                               |
| └─ status                  | string        | 状态        | 订单状态                               |
| └─ payMessage              | string        | 支付信息      | 支付信息 (可选)                          |
| └─ orderType               | string        | 订单类型      | 卡订单类型                              |
| └─ createdOn               | DateTime      | 创建时间      | 创建时间                               |
| └─ modifiedOn              | DateTime      | 修改时间      | 修改时间                               |
| └─ paidOn                  | DateTime      | 支付时间      | 支付时间                               |
| └─ completedOn             | DateTime      | 完成时间      | 完成时间                               |
| └─ customerOrderNo         | string        | 商户订单号     | 商户请求订单号（确保唯一性）(可选)                 |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【标准模式】卡冻结

**接口地址：** POST /v1/orders/standard/block

**功能描述：** 【标准模式】卡冻结

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 要销卡的卡片唯一标识符 (必填)        |
| customerOrderNo | body   | string | 否    | 商户订单号 | 客户系统的订单编号，用于幂等性控制 (可选) |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/block" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "BLK20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115001",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "ShareBalance"
    },
    "note": "冻结卡操作",
    "isBlocked": true,
    "status": "Pending",
    "failureReason": null,
    "orderType": "CardBlock",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": null,
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号 (必填)                              |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ note             | string   | 备注        | 备注 (必填)                                |
| ├─ isBlocked        | boolean  | 是否渠道已冻结   | 是否渠道已冻结                                |
| ├─ status           | string   | 状态        | 订单状态                                   |
| ├─ failureReason    | string   | 失败原因      | 失败原因 (必填)                              |
| └─ orderType        | string   | 订单类型      | 订单类型                                   |
| └─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| └─ modifiedOn       | DateTime | 修改时间      | 修改时间                                   |
| └─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 商户请求订单号（确保唯一性）(可选)                     |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【标准模式】卡解冻

**接口地址：** POST /v1/orders/standard/unblock

**功能描述：** 【标准模式】卡解冻

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 卡ID (必填)              |
| customerOrderNo | body   | string | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/unblock" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "UBK20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "ShareBalance"
    },
    "note": "解冻卡操作",
    "status": "Pending",
    "failureReason": null,
    "orderType": "CardUnblock",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": null,
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号 (必填)                              |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ note             | string   | 备注        | 备注 (必填)                                |
| ├─ status           | string   | 状态        | 订单状态                                   |
| ├─ failureReason    | string   | 失败原因      | 失败原因 (必填)                              |
| └─ orderType        | string   | 订单类型      | 订单类型                                   |
| └─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| └─ modifiedOn       | DateTime | 修改时间      | 修改时间                                   |
| └─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 商户请求订单号（确保唯一性）(可选)                     |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【标准模式】销卡

**接口地址：** POST /v1/orders/standard/cancel

**功能描述：** 【标准模式】销卡

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 卡ID (必填)              |
| customerOrderNo | body   | string | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/cancel" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "CNL20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "Standard"
    },
    "fee": 100.0,
    "chargeMethodType": "FixedValue",
    "fixedValue": 100.0,
    "percent": 0.0,
    "settleAmount": 100.0,
    "note": "销卡操作",
    "status": "Completed",
    "settleStatus": "Completed",
    "orderType": "CardCancel",
    "failureReason": null,
    "createdOn": "2025-01-15T10:00:00Z",
    "completedOn": "2025-01-15T10:05:00Z",
    "customerOrderNo": "CNL20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号                                   |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ fee              | decimal  | 销卡手续费     | 销卡手续费                                  |
| ├─ chargeMethodType | string   | 收费方式类型    | 收费方式类型：FixedValue-固定金额，Percentage-百分比 |
| ├─ fixedValue       | decimal  | 固定收费金额    | 固定收费金额（当chargeMethodType为FixedValue时）   |
| ├─ percent          | decimal  | 收费百分比     | 收费百分比（当chargeMethodType为Percentage时）。小数格式 |
| ├─ settleAmount     | decimal  | 结算金额      | 结算金额                                   |
| ├─ note             | string   | 备注信息      | 备注信息                                   |
| ├─ status           | string   | 订单状态      | 订单状态：Pending-处理中，Completed-已完成，Failure-处理失败 |
| ├─ settleStatus     | string   | 结算状态      | 结算状态：Pending-待结算，WaitTransfer-等待转账，Completed-已完成 |
| ├─ orderType        | string   | 订单类型      | 订单类型：CardCancel                        |
| ├─ failureReason    | string   | 失败原因      | 失败原因（当订单失败时）                           |
| ├─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| ├─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 商户请求订单号（确保唯一性）(可选)                     |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【标准模式】卡余额转出

**接口地址：** POST /v1/orders/standard/withdraw

**功能描述：** 【标准模式】卡余额转出

#### 请求参数

| 参数名称            | 参数位置   | 参数类型    | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|---------|------|-------|-----------------------|
| Authorization   | header | string  | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string  | 是    | 内容类型  | application/json      |
| cardId          | body   | string  | 是    | 卡ID   | 卡ID (必填)              |
| withdrawAmount  | body   | decimal | 否    | 转出金额  | 转出金额                  |
| customerOrderNo | body   | string  | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/standard/withdraw" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "withdrawAmount": 50.0,
        "customerOrderNo": "WTD20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardId": "CARD123456",
    "withdrawAmount": 100.0,
    "withdrawFee": 2.5,
    "totalAmount": 102.5,
    "status": "Pending",
    "orderType": "CardWithdraw",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": null,
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称               | 参数类型     | 中文名称  | 参数描述                    |
|--------------------|----------|-------|-------------------------|
| responseId         | string   | 响应ID  | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError           | boolean  | 是否有错误 | 是否有错误发生                 |
| errorCode          | string   | 错误码   | 错误代码                    |
| errorMessage       | string   | 错误信息  | 错误信息                    |
| data               | object   | 数据    |                         |
| ├─ orderNo         | string   | 订单编号  | 订单编号 (必填)               |
| ├─ cardId          | string   | 卡ID   | 卡ID (必填)                |
| ├─ withdrawAmount  | decimal  | 转出金额  | 转出金额                    |
| ├─ withdrawFee     | decimal  | 转出手续费 | 转出手续费                   |
| ├─ totalAmount     | decimal  | 订单总金额 | 总金额（转出金额+手续费）           |
| ├─ status          | string   | 状态    | 订单状态：Pending(待处理)、Completed(已完成)、Failure(失败) |
| ├─ orderType       | string   | 订单类型  | 订单类型，固定值：CardWithdraw     |
| ├─ createdOn       | DateTime | 创建时间  | 创建时间                    |
| ├─ modifiedOn      | DateTime | 修改时间  | 修改时间                    |
| ├─ completedOn     | DateTime | 完成时间  | 完成时间，未完成时为null          |
| └─ customerOrderNo | string   | 商户订单号 | 商户请求订单号 (可选)            |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### GET 标准模式类型的订单查询

包括：开卡、充值、冻结、解冻、销卡、卡余额转出

**接口地址：** GET /v1/orders/standard

**功能描述：** 标准模式类型的订单查询。

包括：开卡、充值、冻结、解冻、销卡、卡余额转出

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                                                                                                       |
|-----------------|--------|--------|------|-------|------------------------------------------------------------------------------------------------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token}                                                                                      |
| orderType       | query  | string | 是    | 订单类型  | 订单类型: ApplyCard 开卡订单、CardTopUp 充值订单、CardCancel 销卡订单、CardBlock 卡冻结订单、CardUnblock 卡解冻订单、CardWithdraw 卡余额转出订单 |
| orderNo         | query  | string | 否    | 订单号   | 订单号 (可选)                                                                                                   |
| customerOrderNo | query  | string | 否    | 商户订单号 | 商户订单号 (可选)                                                                                                 |

#### 请求示例

```bash
# 使用订单号查询
curl -X GET "https://test.cardepass.com/openapi/v1/orders/standard?orderType=ApplyCard&orderNo=ORD202501150001" \
  -H "Authorization: Bearer your_access_token"

# 使用客户订单号查询
curl -X GET "https://test.cardepass.com/openapi/v1/orders/standard?orderType=ApplyCard&customerOrderNo=CUST202501150001" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

##### 开卡订单查询响应示例 (orderType=ApplyCard)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115001",
    "productInfo": {
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardModel": "Standard"
    },
    "totalTopUpAmount": 1000.00,
    "totalFee": 5.00,
    "totalPayAmount": 1005.00,
    "totalCardCount": 1,
    "totalOpened": 1,
    "status": "Completed",
    "orderType": "ApplyCard",
    "createdOn": "2025-01-15T10:30:00Z",
    "modifiedOn": "2025-01-15T10:35:00Z",
    "completedOn": "2025-01-15T10:35:00Z",
    "customerOrderNo": "CUST20250115001"
  }
}
```
##### 充值订单查询响应示例 (orderType=CardTopUp)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115003",
    "cardInfo": {
      "cardId": "CARD123456",
      "cardAlias": "我的美元卡",
      "maskedCardNumber": "****1234"
    },
    "topUpAmount": 200.00,
    "fee": 1.00,
    "totalAmount": 201.00,
    "status": "Completed",
    "orderType": "CardTopUp",
    "createdOn": "2025-01-15T16:10:00Z",
    "modifiedOn": "2025-01-15T16:15:00Z",
    "completedOn": "2025-01-15T16:15:00Z",
    "customerOrderNo": "CUST20250115003"
  }
}
```
##### 卡余额转出订单查询响应示例 (orderType=CardWithdraw)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115002",
    "cardId": "CARD123456",
    "withdrawAmount": 500.00,
    "withdrawFee": 2.50,
    "totalAmount": 502.50,
    "status": "Processing",
    "orderType": "CardWithdraw",
    "createdOn": "2025-01-15T14:20:00Z",
    "modifiedOn": "2025-01-15T14:20:00Z",
    "completedOn": null,
    "customerOrderNo": "CUST20250115002"
  }
}
```

##### 卡注销订单查询响应示例 (orderType=CardCancel)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115004",
    "cardId": "CARD123456",
    "cardAlias": "我的美元卡",
    "maskedCardNumber": "****1234",
    "status": "Completed",
    "orderType": "CardCancel",
    "createdOn": "2025-01-15T18:00:00Z",
    "modifiedOn": "2025-01-15T18:05:00Z",
    "completedOn": "2025-01-15T18:05:00Z",
    "customerOrderNo": "CUST20250115004"
  }
}
```

##### 卡冻结订单查询响应示例 (orderType=CardBlock)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115005",
    "cardId": "CARD123456",
    "cardAlias": "我的美元卡",
    "maskedCardNumber": "****1234",
    "blockReason": "用户主动冻结",
    "status": "Completed",
    "orderType": "CardBlock",
    "createdOn": "2025-01-15T20:00:00Z",
    "modifiedOn": "2025-01-15T20:01:00Z",
    "completedOn": "2025-01-15T20:01:00Z",
    "customerOrderNo": "CUST20250115005"
  }
}
```

##### 卡解冻订单查询响应示例 (orderType=CardUnblock)

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD20250115006",
    "cardId": "CARD123456",
    "cardAlias": "我的美元卡",
    "maskedCardNumber": "****1234",
    "status": "Completed",
    "orderType": "CardUnblock",
    "createdOn": "2025-01-15T22:00:00Z",
    "modifiedOn": "2025-01-15T22:01:00Z",
    "completedOn": "2025-01-15T22:01:00Z",
    "customerOrderNo": "CUST20250115006"
  }
}
```



#### 响应参数说明

| 参数名称 | 参数类型 | 中文名称 | 参数描述    |
|------|------|------|---------|
| data |      | 数据   | 标准卡订单详情 |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

## 共享余额模式订单管理

### POST 【共享余额模式】开卡申请

**接口地址：** POST /v1/orders/sharebalance/apply

**功能描述：** 【共享余额模式】开卡申请

#### 请求参数

| 参数名称            | 参数位置   | 参数类型    | 是否必填 | 中文名称      | 参数描述                  |
|-----------------|--------|---------|------|-----------|-----------------------|
| Authorization   | header | string  | 是    | 授权头       | Bearer {access_token} |
| Content-Type    | header | string  | 是    | 内容类型      | application/json      |
| productCode     | body   | string  | 是    | 产品编码      | 卡产品编码                 |
| cardCurrency    | body   | Currency | 是    | 币种        | 币种枚举值，如：USD、EUR、CNY等 |
| maxAuthAmount   | body   | decimal | 是    | 单笔限额      | 单笔交易限额（最小值为1）              |
| maxCreditAmount | body   | decimal | 是    | 总额度上限     | 单卡消费总额度（必须为整数，最小值为1）     |
| cardAlias       | body   | string  | 否    | 卡别名       | 卡别名                   |
| customerOrderNo | body   | string  | 否    | 商户订单号     | 商户请求订单号（确保唯一性） (可选)   |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/sharebalance/apply" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "productCode": "PROD001",
        "cardCurrency": "USD",
        "maxAuthAmount": 500.0,
        "maxCreditAmount": 10000.0,
        "cardAlias": "我的美元卡",
        "customerOrderNo": "SB20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "productInfo": {
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardModel": "ShareBalance",
      "cardCurrency": "USD"
    },
    "quantity": 1,
    "maxAuthAmount": 500.0,
    "maxCreditAmount": 10000.0,
    "totalAmount": 5.0,
    "transAmount": 5.0,
    "transFee": 5.0,
    "openedQty": 1,
    "cardInfos": [
      {
        "cardId": "CARD789012345",
        "cardNumber": "4***********1234",
        "expiryDate": "12/28",
        "cvv": "***",
        "status": "Active"
      }
    ],
    "note": "备注信息",
    "status": "Completed",
    "orderType": "ApplyCard",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": "2025-01-15T10:00:00Z",
    "customerOrderNo": "SB20250115001"
  }
}
```

#### 响应参数说明

| 参数名称               | 参数类型          | 中文名称        | 参数描述                               |
|--------------------|---------------|-------------|------------------------------------|
| responseId         | string        | 响应ID        | 响应Id，需调用方保存，用于排查调用遇到的问题            |
| hasError           | boolean       | 是否有错误       | 是否有错误发生                            |
| errorCode          | string        | 错误码         | 错误代码                               |
| errorMessage       | string        | 错误信息        | 错误信息                               |
| data               | object        | 数据          |                                    |
| ├─ orderNo         | string        | 订单编号        | 订单编号                               |
| ├─ productInfo     | object        | 产品信息        |                                    |
| 　├─ productCode   | string        | 产品编码        | 产品编码                              |
| 　├─ productName   | string        | 产品名称        | 产品名称                              |
| 　├─ cardModel     | string        | 卡模式         | ShareBalance=共享余额模式                |
| 　└─ cardCurrency  | Currency      | 币种          | 卡结算币种                              |
| ├─ quantity        | integer       | 申请数量        | 开卡数                                |
| ├─ maxAuthAmount   | decimal       | 单笔限额        | 单笔交易限额                             |
| ├─ maxCreditAmount | decimal       | 总额度上限       | 单卡消费总额度（必须为整数，最小值为1）                |
| ├─ totalAmount     | decimal       | 订单总金额       | 总交易金额                              |
| ├─ transAmount     | decimal       | 交易金额        | 交易金额                               |
| └─ transFee        | decimal       | 手续费         | 开卡手续费(交易手续费)                       |
| └─ openedQty       | integer       | 已开卡数        | 已开卡数                               |
| ├─ cardInfos       | array[object] | 已开卡信息       | 已开卡信息列表                            |
| 　├─ cardId        | string        | 卡ID          | 卡唯一标识                              |
| 　├─ cardNumber    | string        | 卡号          | 脱敏后的卡号                             |
| 　├─ expiryDate    | string        | 有效期         | 卡有效期，格式：MM/YY                      |
| 　├─ cvv           | string        | CVV安全码      | 脱敏后的CVV                            |
| 　└─ status        | string        | 卡状态         | 卡状态                                |
| └─ note            | string        | 备注          | 备注                                 |
| └─ status          | string        | 状态          | 订单状态：Pending-处理中，Completed-已完成交易，Failure-处理失败 |
| └─ orderType       | string        | 订单类型        | 订单类型                               |
| └─ createdOn       | DateTime      | 创建时间        | 创建时间                               |
| └─ modifiedOn      | DateTime      | 修改时间        | 修改时间                               |
| └─ completedOn     | DateTime      | 完成时间        | 完成时间                               |
| └─ customerOrderNo | string        | 商户订单号       | 客户订单号                              |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【共享余额模式】修改限额

**接口地址：** POST /v1/orders/sharebalance/creditLimit

**功能描述：** 【共享余额模式】修改限额

#### 请求参数

| 参数名称            | 参数位置   | 参数类型    | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|---------|------|-------|-----------------------|
| Authorization   | header | string  | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string  | 是    | 内容类型  | application/json      |
| cardId          | body   | string  | 是    | 卡ID   | 卡ID                    |
| customerOrderNo | body   | string  | 否    | 商户订单号 | 商户请求订单号（确保唯一性）        |
| maxAuthAmount   | body   | decimal | 是    | 单笔限额  | 单笔交易限额（必须为整数）            |
| maxCreditAmount | body   | decimal | 是    | 总额度上限 | 单卡消费总额度（必须为整数，最小值为1）     |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/sharebalance/creditLimit" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD789012",
        "maxAuthAmount": 1000.0,
        "maxCreditAmount": 20000.0,
        "customerOrderNo": "LMT20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "CL20250115001",
    "cardId": "CARD789012",
    "maxAuthAmount": 1000.0,
    "maxCreditAmount": 20000.0,
    "status": "Pending",
    "orderType": "ModifyCreditLimit",
    "failureReason": null,
    "createdOn": "2025-01-15T10:00:00Z",
    "completedOn": null,
    "customerOrderNo": "LMT20250115001"
  }
}
```

#### 响应参数说明

| 参数名称               | 参数类型     | 中文名称  | 参数描述                    |
|--------------------|----------|-------|-------------------------|
| responseId         | string   | 响应ID  | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError           | boolean  | 是否有错误 | 是否有错误发生                 |
| errorCode          | string   | 错误码   | 错误代码                    |
| errorMessage       | string   | 错误信息  | 错误信息                    |
| data               | object   | 数据    |                         |
| ├─ orderNo         | string   | 订单编号  | 共享卡限额修改订单编号             |
| ├─ cardId          | string   | 卡ID   | 卡ID                     |
| ├─ maxAuthAmount   | decimal  | 单笔限额  | 单笔交易限额（必须为整数）            |
| ├─ maxCreditAmount | decimal  | 总额度上限 | 单卡消费总额度（必须为整数，最小值为1）     |
| ├─ status          | string   | 状态    | 卡限额修改状态 (Pending: 处理中, Completed: 已完成, Failure: 处理失败) |
| └─ orderType       | string   | 订单类型  | 订单类型                    |
| ├─ failureReason   | string   | 失败原因  | 失败原因 (可选)                |
| └─ createdOn       | DateTime | 创建时间  | 创建时间                    |
| └─ completedOn     | DateTime | 完成时间  | 完成时间                    |
| └─ customerOrderNo | string   | 商户订单号 | 客户订单号                   |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【共享余额模式】冻结卡

**接口地址：** POST /v1/orders/sharebalance/block

**功能描述：** 【共享余额模式】冻结卡

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 卡ID (必填)              |
| customerOrderNo | body   | string | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/sharebalance/block" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "CUST20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "Standard"
    },
    "note": "备注信息",
    "isBlocked": false,
    "status": "Completed",
    "failureReason": "",
    "orderType": "CardBlock",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": "2025-01-15T10:00:00Z",
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号                                   |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ note             | string   | 备注        | 备注                                     |
| ├─ isBlocked        | boolean  | 是否渠道已冻结   | 是否渠道已冻结                                |
| ├─ status           | string   | 状态        | 订单状态：Pending-处理中，Completed-已完成，Failure-处理失败 |
| ├─ failureReason    | string   | 失败原因      | 失败原因（可选，仅在失败时有值）                       |
| └─ orderType        | string   | 订单类型      | 订单类型                                   |
| └─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| └─ modifiedOn       | DateTime | 修改时间      | 修改时间                                   |
| └─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 客户请求订单号（确保唯一性）                         |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【共享余额模式】解冻卡

**接口地址：** POST /v1/orders/sharebalance/unblock

**功能描述：** 【共享余额模式】解冻卡

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 卡ID (必填)              |
| customerOrderNo | body   | string | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/sharebalance/unblock" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "CUST20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "Standard"
    },
    "note": "备注信息",
    "status": "Completed",
    "failureReason": "",
    "orderType": "CardUnblock",
    "createdOn": "2025-01-15T10:00:00Z",
    "modifiedOn": "2025-01-15T10:00:00Z",
    "completedOn": "2025-01-15T10:00:00Z",
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号                                   |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ note             | string   | 备注        | 备注                                     |
| ├─ status           | string   | 状态        | 订单状态：Pending=待处理, Completed=已完成, Failure=失败 |
| ├─ failureReason    | string   | 失败原因      | 失败原因（可选）                               |
| └─ orderType        | string   | 订单类型      | 订单类型                                   |
| └─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| └─ modifiedOn       | DateTime | 修改时间      | 修改时间                                   |
| └─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 客户请求订单号（确保唯一性）                         |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### POST 【共享余额模式】销卡

**接口地址：** POST /v1/orders/sharebalance/cancel

**功能描述：** 【共享余额模式】销卡

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                  |
|-----------------|--------|--------|------|-------|-----------------------|
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token} |
| Content-Type    | header | string | 是    | 内容类型  | application/json      |
| cardId          | body   | string | 是    | 卡ID   | 卡ID (必填)              |
| customerOrderNo | body   | string | 否    | 商户订单号 | 商户请求订单号（确保唯一性）(可选)    |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/orders/sharebalance/cancel" \
  -H "Authorization: Bearer your_access_token" \
  -H "Content-Type: application/json" \
  -d '{
        "cardId": "CARD123456",
        "customerOrderNo": "CUST20250115001"
  }'
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "orderNo": "ORD12345678",
    "cardInfo": {
      "cardId": "CARD123456",
      "productCode": "PROD001",
      "productName": "美元虚拟卡",
      "cardCurrency": "USD",
      "maskCardNumber": "504232***4234",
      "cardModel": "ShareBalance"
    },
    "fee": 100.0,
    "chargeMethodType": "Fixed",
    "fixedValue": 100.0,
    "percent": 0.0,
    "note": "销卡操作",
    "status": "Pending",
    "orderType": "CardCancel",
    "settleStatus": null,
    "failureReason": null,
    "createdOn": "2025-01-15T10:00:00Z",
    "completedOn": null,
    "customerOrderNo": "CUST20250115001"
  }
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        |                                        |
| ├─ orderNo          | string   | 订单编号      | 订单编号                                   |
| ├─ cardInfo         | object   | 卡信息       |                                        |
| 　├─ cardId         | string   | 卡ID       | 卡ID                                    |
| 　├─ productCode    | string   | 产品编码      | 产品编码                                   |
| 　├─ productName    | string   | 产品名称      | 产品名称                                   |
| 　├─ cardCurrency   | string   | 支持的结算币种列表 | 结算币种                                   |
| 　├─ maskCardNumber | string   | 脱敏卡号      | 脱敏卡号： 卡号前6位 + 后4位非脱敏。例如： 504232***4234 |
| 　└─ cardModel      | string   | 卡模式       | Standard=标准模式, ShareBalance=共享余额模式     |
| ├─ fee              | decimal  | 销卡手续费     | 销卡手续费                                  |
| ├─ chargeMethodType | string   | 收费方式      | 收费方式                                   |
| ├─ fixedValue       | decimal  | 固定金额      | 固定金额                                   |
| ├─ percent          | decimal  | 百分比       | 百分比。小数格式                               |
| ├─ feeChargeDetails | array    | 费用明细      | 费用收取明细列表                               |
| ├─ feePricingStandard | object | 费用定价标准   | 费用定价标准信息                               |
| ├─ isUseNewVersionPricing | boolean | 是否使用新版定价 | 是否使用新版本定价规则                           |
| ├─ note             | string   | 备注        | 备注                                     |
| ├─ cancelCardSource | string   | 销卡来源      | 销卡操作来源                                 |
| └─ status           | string   | 状态        | 订单状态。可能值：Pending（待处理）、Completed（已完成）、Failure（失败） |
| └─ orderType        | string   | 订单类型      | 订单类型                                   |
| └─ settleStatus     | string   | 结算状态      | 结算状态                                   |
| └─ failureReason    | string   | 失败原因      | 失败原因（可选）                               |
| └─ createdOn        | DateTime | 创建时间      | 创建时间                                   |
| └─ completedOn      | DateTime | 完成时间      | 完成时间                                   |
| └─ customerOrderNo  | string   | 商户订单号     | 客户请求订单号（确保唯一性）                         |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### GET 【共享余额模式】订单查询

包括：开卡、修改限额、冻结、解冻、销卡

**接口地址：** GET /v1/orders/sharebalance

**功能描述：** 【共享余额模式】订单查询。

包括：开卡、修改限额、冻结、解冻、销卡

#### 请求参数

| 参数名称            | 参数位置   | 参数类型   | 是否必填 | 中文名称  | 参数描述                                                                                        |
|-----------------|--------|--------|------|-------|---------------------------------------------------------------------------------------------|  
| Authorization   | header | string | 是    | 授权头   | Bearer {access_token}                                                                       |
| orderType       | query  | string | 是    | 订单类型  | 订单类型：ApplyCard（开卡订单）、CreditLimit（调整限额）、CardCancel（销卡订单）、CardBlock（卡冻结订单）、CardUnblock（卡解冻订单） |
| orderNo         | query  | string | 否    | 订单号   | 系统生成的订单号，与customerOrderNo二选一必填                                                                |
| customerOrderNo | query  | string | 否    | 商户订单号 | 商户请求订单号，与orderNo二选一必填                                                                        |

#### 请求示例

```bash
# 查询开卡订单 (ApplyCard)
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=ApplyCard&orderNo=ORD202401010001" \
  -H "Authorization: Bearer your_access_token"

# 查询开卡订单 - 根据商户订单号
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=ApplyCard&customerOrderNo=MERCHANT_APPLY_001" \
  -H "Authorization: Bearer your_access_token"

# 查询额度调整订单 (CreditLimit)
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CreditLimit&orderNo=ORD202401010002" \
  -H "Authorization: Bearer your_access_token"

# 查询额度调整订单 - 根据商户订单号
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CreditLimit&customerOrderNo=MERCHANT_LIMIT_001" \
  -H "Authorization: Bearer your_access_token"

# 查询销卡订单 (CardCancel)
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardCancel&orderNo=ORD202401010003" \
  -H "Authorization: Bearer your_access_token"

# 查询销卡订单 - 根据商户订单号
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardCancel&customerOrderNo=MERCHANT_CANCEL_001" \
  -H "Authorization: Bearer your_access_token"

# 查询冻结卡订单 (CardBlock)
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardBlock&orderNo=ORD202401010004" \
  -H "Authorization: Bearer your_access_token"

# 查询冻结卡订单 - 根据商户订单号
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardBlock&customerOrderNo=MERCHANT_BLOCK_001" \
  -H "Authorization: Bearer your_access_token"

# 查询解冻卡订单 (CardUnblock)
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardUnblock&orderNo=ORD202401010005" \
  -H "Authorization: Bearer your_access_token"

# 查询解冻卡订单 - 根据商户订单号
curl -X GET "https://test.cardepass.com/openapi/v1/orders/sharebalance?orderType=CardUnblock&customerOrderNo=MERCHANT_UNBLOCK_001" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

##### 开卡订单查询响应示例 (orderType=ApplyCard)

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "status": "Completed",
    "orderType": "ApplyCard",
    "createdOn": "2024-01-01T10:00:00Z",
    "modifiedOn": "2024-01-01T10:30:00Z",
    "completedOn": "2024-01-01T10:30:00Z",
    "customerOrderNo": "MERCHANT_APPLY_001",
    "orderNo": "ORD202401010001",
    "cardInfo": {
      "cardNo": "1234567890123456",
      "maskedCardNo": "123456******3456",
      "cardStatus": "Active"
    },
    "note": "开卡申请已完成",
    "failureReason": null
  }
}
```

##### 额度调整订单查询响应示例 (orderType=CreditLimit)

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "status": "Completed",
    "orderType": "CreditLimit",
    "createdOn": "2024-01-01T11:00:00Z",
    "modifiedOn": "2024-01-01T11:05:00Z",
    "completedOn": "2024-01-01T11:05:00Z",
    "customerOrderNo": "MERCHANT_LIMIT_001",
    "orderNo": "ORD202401010002",
    "cardInfo": {
      "cardNo": "1234567890123456",
      "maskedCardNo": "123456******3456",
      "cardStatus": "Active"
    },
    "note": "额度调整已完成",
    "failureReason": null
  }
}
```

##### 销卡订单查询响应示例 (orderType=CardCancel)

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "status": "Completed",
    "orderType": "CardCancel",
    "createdOn": "2024-01-01T12:00:00Z",
    "modifiedOn": "2024-01-01T12:10:00Z",
    "completedOn": "2024-01-01T12:10:00Z",
    "customerOrderNo": "MERCHANT_CANCEL_001",
    "orderNo": "ORD202401010003",
    "cardInfo": {
      "cardNo": "1234567890123456",
      "maskedCardNo": "123456******3456",
      "cardStatus": "Cancelled"
    },
    "note": "销卡已完成",
    "failureReason": null
  }
}
```

##### 冻结卡订单查询响应示例 (orderType=CardBlock)

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "status": "Completed",
    "orderType": "CardBlock",
    "createdOn": "2024-01-01T13:00:00Z",
    "modifiedOn": "2024-01-01T13:02:00Z",
    "completedOn": "2024-01-01T13:02:00Z",
    "customerOrderNo": "MERCHANT_BLOCK_001",
    "orderNo": "ORD202401010004",
    "cardInfo": {
      "cardNo": "1234567890123456",
      "maskedCardNo": "123456******3456",
      "cardStatus": "Blocked"
    },
    "note": "卡片冻结已完成",
    "failureReason": null
  }
}
```

##### 解冻卡订单查询响应示例 (orderType=CardUnblock)

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "status": "Completed",
    "orderType": "CardUnblock",
    "createdOn": "2024-01-01T14:00:00Z",
    "modifiedOn": "2024-01-01T14:01:00Z",
    "completedOn": "2024-01-01T14:01:00Z",
    "customerOrderNo": "MERCHANT_UNBLOCK_001",
    "orderNo": "ORD202401010005",
    "cardInfo": {
      "cardNo": "1234567890123456",
      "maskedCardNo": "123456******3456",
      "cardStatus": "Active"
    },
    "note": "卡片解冻已完成",
    "failureReason": null
  }
}
```

**查询不存在的订单时返回：**
```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": null
}
```

#### 响应参数说明

| 参数名称                | 参数类型     | 中文名称      | 参数描述                                   |
|---------------------|----------|-----------|----------------------------------------|
| responseId          | string   | 响应ID      | 响应Id，需调用方保存，用于排查调用遇到的问题                |
| hasError            | boolean  | 是否有错误     | 是否有错误发生                                |
| errorCode           | string   | 错误码       | 错误代码                                   |
| errorMessage        | string   | 错误信息      | 错误信息                                   |
| data                | object   | 数据        | 订单详情数据，查询不到时为null                      |
| ├─ status           | string   | 订单状态      | 订单处理状态：Pending（待处理）、Processing（处理中）、Completed（已完成）、Failed（失败） |
| ├─ orderType        | string   | 订单类型      | 订单类型：ApplyCard、CreditLimit、CardCancel、CardBlock、CardUnblock |
| ├─ createdOn        | string   | 创建时间      | 订单创建时间，ISO 8601格式                       |
| ├─ modifiedOn       | string   | 修改时间      | 订单最后修改时间，ISO 8601格式                     |
| ├─ completedOn      | string   | 完成时间      | 订单完成时间，ISO 8601格式，未完成时为null             |
| ├─ customerOrderNo  | string   | 商户订单号     | 商户请求时提供的订单号                            |
| ├─ orderNo          | string   | 系统订单号     | 系统生成的订单号                               |
| ├─ cardInfo         | object   | 卡片信息      | 卡片相关信息，仅开卡订单包含                         |
| 　├─ cardNo         | string   | 卡号        | 完整卡号                                   |
| 　├─ maskedCardNo   | string   | 脱敏卡号      | 脱敏处理的卡号                                |
| 　└─ cardStatus     | string   | 卡片状态      | 卡片当前状态                                 |
| ├─ note             | string   | 备注        | 订单处理备注信息                               |
| └─ failureReason    | string   | 失败原因      | 订单失败时的具体原因，成功时为null                    |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

## 客户账户管理

### GET 获取客户资金账户余额信息

**接口地址：** GET /v1/accounts

**功能描述：** 获取客户资金账户余额信息

#### 请求参数

| 参数名称          | 参数位置   | 参数类型   | 是否必填 | 中文名称 | 参数描述                  |
|---------------|--------|--------|------|------|-----------------------|
| Authorization | header | string | 是    | 授权头  | Bearer {access_token} |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/accounts" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": [
    {
      "currency": "USD",
      "amount": 1500.50
    },
    {
      "currency": "EUR",
      "amount": 2300.75
    },
    {
      "currency": "CNY",
      "amount": 10000.00
    }
  ]
}
```

#### 响应参数说明

| 参数名称         | 参数类型    | 中文名称  | 参数描述                    |
|--------------|---------|-------|-------------------------|
| responseId   | string  | 响应ID  | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError     | boolean | 是否有错误 | 是否有错误发生                 |
| errorCode    | string  | 错误码   | 错误代码                    |
| errorMessage | string  | 错误信息  | 错误信息                    |
| data         | array   | 账户余额数据 | 客户各币种账户余额信息数组           |
| ├─ currency  | string  | 币种代码  | 币种代码，如：USD、EUR、CNY等     |
| └─ amount    | decimal | 可用余额  | 该币种的可用余额金额              |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### GET 分页查询卡资金明细

**接口地址：** GET /v1/accounts/cardAccountLogs

**功能描述：** 【标准模式】分页查询卡资金明细（不含交易），用于查询指定卡片的资金流水记录，包括开卡、充值、注销等各类资金变动明细

#### 请求参数

| 参数名称                | 参数位置   | 参数类型     | 是否必填 | 中文名称 | 参数描述                  |
|---------------------|--------|----------|------|------|-----------------------|
| Authorization       | header | string   | 是    | 授权头  | Bearer {access_token} |
| cardId              | query  | string   | 否    | 卡片ID | 卡ID (可选)              |
| transactionDateFrom | query  | DateTime | 否    | 开始日期 | 开始交易日期 (格式: YYYY-MM-DDTHH:mm:ssZ) |
| transactionDateTo   | query  | DateTime | 否    | 结束日期 | 结束交易日期 (格式: YYYY-MM-DDTHH:mm:ssZ) |
| pageIndex           | query  | integer  | 否    | 页码   | 页码，默认为1               |
| pageSize            | query  | integer  | 否    | 页大小  | 每页数量，默认为10            |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/accounts/cardAccountLogs?cardId=CARD123456&pageIndex=1&pageSize=10" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "pageIndex": 1,
    "pageSize": 10,
    "totalCount": 25,
    "totalPages": 3,
    "items": [
      {
        "accountLogId": "log_123456789",
        "cardOrderNo": "order_123456",
        "cardAccountLogType": "CardTopUp",
        "cardInfo": {
          "cardId": "CARD123456",
          "maskedCardNumber": "****1234"
        },
        "fundsDirection": "Income",
        "transAmount": {
          "amount": 100.50,
          "currency": "USD"
        },
        "totalFee": {
          "amount": 2.50,
          "currency": "USD"
        },
        "feeItems": [
          {
            "feeType": "ProcessingFee",
            "amount": {
              "amount": 2.50,
              "currency": "USD"
            }
          }
        ],
        "totalAmount": {
          "amount": 103.00,
          "currency": "USD"
        },
        "status": "Completed",
        "failureReason": null,
        "transTime": "2024-01-15T10:30:00Z",
        "completedTime": "2024-01-15T10:31:00Z",
        "note": "卡充值"
      }
    ]
  }
}
```

#### 响应参数说明

| 参数名称                        | 参数类型          | 中文名称         | 参数描述                    |
|------------------------------|---------------|--------------|-------------------------|
| responseId                   | string        | 响应ID         | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError                     | boolean       | 是否有错误        | 是否有错误发生                 |
| errorCode                    | string        | 错误码          | 错误代码                    |
| errorMessage                 | string        | 错误信息         | 错误信息                    |
| data                         | object        | 数据           | 分页数据                    |
| ├─ pageIndex                 | integer       | 页码           | 当前页码                    |
| ├─ pageSize                  | integer       | 页大小          | 每页数量                    |
| ├─ totalCount                | integer       | 总记录数         | 总记录数                    |
| ├─ totalPages                | integer       | 总页数          | 总页数                     |
| └─ items                     | array[object] | 明细列表         | 卡账户明细列表                 |
| 　　├─ accountLogId          | string        | 账户明细ID       | 账户明细唯一标识                |
| 　　├─ cardOrderNo           | string        | 卡订单号         | 批次订单号 (可选)              |
| 　　├─ cardAccountLogType    | string        | 明细类型         | 卡账户交易明细类型               |
| 　　├─ cardInfo              | object        | 卡信息          | 卡基本信息                   |
| 　　├─ fundsDirection        | string        | 资金方向         | Income-收入, Expenditure-支出 |
| 　　├─ transAmount           | object        | 交易金额         | 交易金额对象                  |
| 　　├─ totalFee              | object        | 总手续费         | 总手续费对象                  |
| 　　├─ feeItems              | array[object] | 费用明细         | 费用明细列表                  |
| 　　├─ totalAmount           | object        | 总金额          | 总金额对象                   |
| 　　├─ status                | string        | 状态           | Pending-处理中, Completed-已完成, Failure-处理失败 |
| 　　├─ failureReason         | string        | 失败原因         | 处理失败时的原因说明 (可选)         |
| 　　├─ transTime             | DateTime      | 交易时间         | 交易发生时间                  |
| 　　├─ completedTime         | DateTime      | 完成时间         | 交易完成时间 (可选)             |
| 　　└─ note                  | string        | 备注           | 备注信息 (可选)               |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

### GET 分页查询客户账户资金明细

**接口地址：** GET /v1/accounts/accountLogs

**功能描述：** 分页查询客户账户资金明细，用于查询客户账户的资金流水记录，包括充值、转出、消费、退款等各类交易明细

#### 请求参数

| 参数名称                | 参数位置   | 参数类型     | 是否必填 | 中文名称 | 参数描述                  |
|---------------------|--------|----------|------|------|-----------------------|
| Authorization       | header | string   | 是    | 授权头  | Bearer {access_token} |
| transactionDateFrom | query  | DateTime | 否    | 开始日期 | 开始交易日期 (格式: YYYY-MM-DDTHH:mm:ssZ) |
| transactionDateTo   | query  | DateTime | 否    | 结束日期 | 结束交易日期 (格式: YYYY-MM-DDTHH:mm:ssZ) |
| pageIndex           | query  | integer  | 否    | 页码   | 页码，默认为1               |
| pageSize            | query  | integer  | 否    | 页大小  | 每页数量，默认为10            |

#### 请求示例

```bash
curl -X GET "https://test.cardepass.com/openapi/v1/accounts/accountLogs?pageIndex=1&pageSize=10" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "00000000-0000-0000-0000-000000000000",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "pageIndex": 1,
    "pageSize": 10,
    "totalCount": 50,
    "totalPages": 5,
    "items": [
      {
        "id": "log_987654321",
        "accountTransType": "AccountTopUp",
        "fundsDirection": "Income",
        "currency": "USD",
        "transAmount": 500.00,
        "availableBalance": 1500.50,
        "blockedBalance": 0.00,
        "orderNo": "order_123456",
        "note": "账户充值",
        "cardInfo": {
          "cardId": "CARD123456",
          "maskedCardNumber": "****1234"
        },
        "transTime": "2024-01-15T09:30:00Z"
      }
    ]
  }
}
```

#### 响应参数说明

| 参数名称                     | 参数类型          | 中文名称         | 参数描述                    |
|---------------------------|---------------|--------------|-------------------------|
| responseId                | string        | 响应ID         | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError                  | boolean       | 是否有错误        | 是否有错误发生                 |
| errorCode                 | string        | 错误码          | 错误代码                    |
| errorMessage              | string        | 错误信息         | 错误信息                    |
| data                      | object        | 数据           | 分页数据                    |
| ├─ pageIndex              | integer       | 页码           | 当前页码                    |
| ├─ pageSize               | integer       | 页大小          | 每页数量                    |
| ├─ totalCount             | integer       | 总记录数         | 总记录数                    |
| ├─ totalPages             | integer       | 总页数          | 总页数                     |
| └─ items                  | array[object] | 明细列表         | 客户账户明细列表                |
| 　　├─ id                 | string        | 流水号          | 流水唯一标识                  |
| 　　├─ accountTransType   | string        | 交易类型         | 账户交易类型                  |
| 　　├─ fundsDirection     | string        | 资金方向         | Income-收入, Expenditure-支出 |
| 　　├─ currency           | string        | 币种           | 账户币种                    |
| 　　├─ transAmount        | decimal       | 交易金额         | 交易金额（分正负）               |
| 　　├─ availableBalance   | decimal       | 可用余额         | 调整后可用余额                 |
| 　　├─ blockedBalance     | decimal       | 冻结余额         | 调整后冻结余额                 |
| 　　├─ orderNo            | string        | 关联订单号        | 关联订单号 (可选)              |
| 　　├─ note               | string        | 备注           | 备注信息 (可选)               |
| 　　├─ cardInfo           | object        | 卡信息          | 卡基本信息 (可选)              |
| 　　└─ transTime          | DateTime      | 交易时间         | 交易发生时间                  |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

## 交易管理

### GET 查询交易流水（分页）

**接口地址：** GET /v1/transactions

**功能描述：** 查询虚拟卡交易流水，支持分页查询

#### 请求参数

| 参数名称              | 参数位置   | 参数类型     | 是否必填 | 中文名称      | 参数描述                                                                                           |
|-------------------|--------|----------|------|-----------|------------------------------------------------------------------------------------------------|
| Authorization     | header | string   | 是    | 授权头       | Bearer {access_token}                                                                          |
| cardId            | query  | string   | 否    | 卡ID       | 指定查询的卡片ID，不传则查询所有卡片的交易                                                                         |
| transactionDateFrom | query  | datetime | 是    | 交易开始时间    | 交易查询开始时间，格式：2024-01-01T00:00:00Z                                                              |
| transactionDateTo | query  | datetime | 是    | 交易结束时间    | 交易查询结束时间，格式：2024-01-01T23:59:59Z                                                              |
| transactionStatus | query  | string   | 否    | 交易状态      | 交易状态筛选：AuthSuccess-预授权成功, AuthFailure-预授权失败, Settled-已入账                                      |
| pageSize          | query  | integer  | 否    | 每页数量      | 每页返回的记录数，默认20，最大100                                                                            |
| pageCursor        | query  | string   | 否    | 分页游标      | 分页游标，用于获取下一页数据。首次查询不传，后续查询传入上一页返回的pageCursor值。当返回"None"时表示已到最后一页                           |

#### 请求示例

```bash
# 查询所有卡片的交易记录
curl -X GET "https://test.cardepass.com/openapi/v1/transactions?transactionDateFrom=2024-01-01T00:00:00Z&transactionDateTo=2024-01-31T23:59:59Z&pageSize=20" \
  -H "Authorization: Bearer your_access_token"

# 查询指定卡片的交易记录
curl -X GET "https://test.cardepass.com/openapi/v1/transactions?cardId=CARD123456&transactionDateFrom=2024-01-01T00:00:00Z&transactionDateTo=2024-01-31T23:59:59Z&transactionStatus=Settled" \
  -H "Authorization: Bearer your_access_token"

# 分页查询（获取下一页）
curl -X GET "https://test.cardepass.com/openapi/v1/transactions?transactionDateFrom=2024-01-01T00:00:00Z&transactionDateTo=2024-01-31T23:59:59Z&pageSize=20&pageCursor=eyJpZCI6IjY1YzNkNGY4..." \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": null,
  "errorMessage": "操作成功",
  "data": {
    "pageCursor": "eyJpZCI6IjY1YzNkNGY4NzEyMzQ1Njc4OWFiY2RlZiJ9",
    "pageSize": 20,
    "data": [
      {
        "id": "65c3d4f871234567890abcdef",
        "authTime": "2024-01-15T10:30:00Z",
        "settleTime": "2024-01-15T10:35:00Z",
        "transAmount": {
          "amount": 99.99,
          "currency": "USD"
        },
        "authAmount": {
          "amount": 99.99,
          "currency": "USD"
        },
        "settledAmount": {
          "amount": 99.99,
          "currency": "USD"
        },
        "cardInfo": {
          "cardId": "CARD123456",
          "maskedCardNumber": "****1234",
          "cardCurrency": "USD"
        },
        "cardAlias": "我的美元卡",
        "authCode": "123456",
        "merchantName": "Amazon.com",
        "merchantCountryCode": "US",
        "merchantCity": "Seattle",
        "merchantState": "WA",
        "merchantZipCode": "98101",
        "merchantDesc": "AMAZON.COM AMZN.COM/BILL WA",
        "status": "Settled",
        "fundsDirection": "Expenditure",
        "transactionType": "Consume",
        "failureReason": null,
        "failureReasonCn": null,
        "note": "在线购物消费"
      }
    ]
  }
}
```

#### 响应参数说明

| 参数名称                        | 参数类型          | 中文名称         | 参数描述                                                                                     |
|------------------------------|---------------|--------------|----------------------------------------------------------------------------------------|
| responseId                   | string        | 响应ID         | 响应Id，需调用方保存，用于排查调用遇到的问题                                                               |
| hasError                     | boolean       | 是否有错误        | 是否有错误发生                                                                                |
| errorCode                    | string        | 错误码          | 错误代码                                                                                   |
| errorMessage                 | string        | 错误信息         | 错误信息                                                                                   |
| data                         | object        | 数据           | 分页查询结果数据                                                                               |
| ├─ pageCursor                | string        | 分页游标         | 下一页的分页游标，"None"表示已到最后一页                                                              |
| ├─ pageSize                  | integer       | 每页数量         | 当前页返回的记录数                                                                              |
| └─ data                      | array[object] | 交易列表         | 交易记录列表                                                                                 |
| 　├─ id                      | string        | 交易ID         | 唯一交易标识符                                                                                |
| 　├─ authTime                | datetime      | 预授权时间        | 交易预授权发生时间                                                                              |
| 　├─ settleTime              | datetime      | 清算时间         | 交易清算完成时间（可选）                                                                           |
| 　├─ transAmount             | object        | 原始交易金额       | 商户收取的原始交易金额                                                                            |
| 　├─ authAmount              | object        | 预授权金额        | 预授权冻结的金额（卡本币）                                                                          |
| 　├─ settledAmount           | object        | 结算金额         | 最终结算的金额（可选）                                                                            |
| 　├─ cardInfo                | object        | 卡片信息         | 关联的卡片信息                                                                                |
| 　　├─ cardId                | string        | 卡片ID         | 卡片唯一标识符                                                                                |
| 　　├─ maskedCardNumber      | string        | 脱敏卡号         | 脱敏处理的卡号                                                                                |
| 　　└─ cardCurrency          | string        | 卡片币种         | 卡片结算币种                                                                                 |
| 　├─ cardAlias               | string        | 卡片别名         | 用户设置的卡片昵称（可选）                                                                          |
| 　├─ authCode                | string        | 授权码          | 交易授权码（可选）                                                                              |
| 　├─ merchantName            | string        | 商户名称         | 交易商户名称                                                                                 |
| 　├─ merchantCountryCode     | string        | 商户国家代码       | 商户所在国家的ISO代码                                                                           |
| 　├─ merchantCity            | string        | 商户城市         | 商户所在城市                                                                                 |
| 　├─ merchantState           | string        | 商户州/省        | 商户所在州或省份                                                                               |
| 　├─ merchantZipCode         | string        | 商户邮编         | 商户邮政编码                                                                                 |
| 　├─ merchantDesc            | string        | 商户描述         | 商户详细描述信息                                                                               |
| 　├─ status                  | string        | 交易状态         | AuthSuccess-预授权成功, AuthFailure-预授权失败, Settled-已入账                                      |
| 　├─ fundsDirection          | string        | 资金方向         | Income-收入, Expenditure-支出                                                              |
| 　├─ transactionType         | string        | 交易类型         | Consume-消费, ConsumeRefund-消费退款, ConsumeDispute-消费争议, DisputeRelease-争议释放, ConsumeReversal-消费冲正, ConsumeRefundReversal-消费退款冲正, AuthQuery-预授权查询, TransFee-交易手续费 |
| 　├─ failureReason           | string        | 失败原因         | 交易失败时的英文原因描述（可选）                                                                       |
| 　├─ failureReasonCn         | string        | 中文失败原因       | 交易失败时的中文原因描述（可选）                                                                       |
| 　└─ note                    | string        | 交易备注         | 交易相关备注信息（可选）                                                                           |

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 403 | 禁止访问 | 检查权限设置   |

---

## Webhook 消息管理

当您的系统未能及时接收或处理 Webhook 推送时，可通过本模块按日期范围、卡ID查询推送到您 Webhook 的消息，并对推送失败的消息重新发送。

查询结果中的 `id`、`type`、`createdTime`、`data` 与实际推送到您 Webhook 的报文字段取值完全一致，可以直接复用同一套验签与幂等逻辑处理查询到的消息；推送状态为 `Completed`、`Failed`、`Error` 的消息可以重新推送（`canResend` 为 `true`）。

#### 消息类型说明（type）

| 取值 | 中文名称 | 说明 |
|-----|------|----|
| ApplyCard | 开卡 | 开卡完成通知 |
| CardTopUp | 卡充值 | 卡充值完成通知 |
| CardPay | 卡消费 | 卡消费（预授权、入账、退款等）通知 |
| AccountBalance | 账户余额变更 | 资金账户余额变动通知，与具体卡片无关 |
| CreditLimit | 修改限额 | 卡限额变更结果通知 |
| CardBlock | 卡冻结 | 卡冻结结果通知 |
| CardUnblock | 卡解冻 | 卡解冻结果通知 |
| CardCancel | 销卡 | 销卡结果通知 |
| CardWithdraw | 卡余额转出 | 卡余额转出结果通知 |

#### 推送状态说明（status）

| 取值 | 中文名称 | 说明 |
|-----|------|----|
| Init | 待推送 | 消息已生成，等待推送 |
| Pending | 推送中 | 正在推送 |
| Completed | 推送成功 | 您的服务已返回 HTTP 200 |
| Error | 推送失败，自动重试中 | 推送未成功，系统会自动重试；此状态下也可手动重发 |
| Failed | 推送失败 | 已达到最大重试次数，不再自动重试；需要手动重发 |
| Cancel | 已取消 | 生成消息时 Webhook 未启用或未订阅该消息类型，未进行推送 |

---

### GET 查询 Webhook 消息（分页）

**接口地址：** GET /v1/webhook-messages

**功能描述：** 按消息创建日期范围查询推送到您 Webhook 的消息，可按卡ID、消息类型、推送状态筛选；按消息创建时间倒序返回，用于核对推送记录、补取未成功接收的消息

#### 请求参数

| 参数名称          | 参数位置 | 参数类型  | 是否必填 | 中文名称        | 参数描述 |
|---------------|------|-------|------|-------------|------------------------------------------------------------------------------------------------------------------------|
| Authorization | header | string | 是    | 授权头         | Bearer {access_token} |
| createdDateFrom | query | string | 是    | 消息创建开始日期/时间 | 支持两种格式：纯日期（如 2026-12-01），视为 UTC 当天 00:00:00；完整时间（如 2026-12-01T16:00:00Z），按精确时间 |
| createdDateTo | query | string | 是    | 消息创建结束日期/时间 | 纯日期（如 2026-12-07），包含该日全天（UTC）；完整时间（如 2026-12-01T16:00:00Z），按精确时间（包含边界）。开始与结束的日期跨度不能超过 31 天 |
| cardId        | query | string | 否    | 卡ID          | 仅查询与该卡相关的消息；不传则查询所有消息 |
| type          | query | string | 否    | 消息类型        | 消息类型筛选，取值见"消息类型说明" |
| status        | query | string | 否    | 推送状态        | 推送状态筛选，取值见"推送状态说明" |
| pageSize      | query | integer | 否    | 每页数量        | 每页返回的记录数，默认20，最大100 |
| pageCursor    | query | string | 否    | 分页游标        | 首次查询不传；后续查询传入上一页响应中的 pageCursor 原值。返回"None"时表示已到最后一页 |

#### 请求示例

```bash
# 查询某一天的消息
curl -X GET "https://test.cardepass.com/openapi/v1/webhook-messages?createdDateFrom=2026-12-01&createdDateTo=2026-12-01" \
  -H "Authorization: Bearer your_access_token"

# 按卡ID查询一段时间内推送失败的消息
curl -X GET "https://test.cardepass.com/openapi/v1/webhook-messages?createdDateFrom=2026-12-01&createdDateTo=2026-12-07&cardId=6b2fde85aa267f6e3667d077&status=Failed&pageSize=50" \
  -H "Authorization: Bearer your_access_token"

# 分页查询（获取下一页）：pageCursor 取上一页响应中的值，原样拼接到请求地址，其余查询条件保持不变
curl -X GET "https://test.cardepass.com/openapi/v1/webhook-messages?createdDateFrom=2026-12-01&createdDateTo=2026-12-07&pageCursor=AbC%2BdEf%2FGhIjKlMn0PqRsTuVwXyZ12%2B3%2F4%3D%3D" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": "",
  "errorMessage": "",
  "data": {
    "pageCursor": "AbC%2BdEf%2FGhIjKlMn0PqRsTuVwXyZ12%2B3%2F4%3D%3D",
    "pageSize": 20,
    "data": [
      {
        "id": "6b2fde85aa267f6e3667d077",
        "type": "CardPay",
        "createdTime": "2026-12-03T10:00:00.000Z",
        "data": "{\"id\":\"TRANS-8f3c1a2b9d7e4f60a1b2c3d4\",\"authTime\":\"2026-12-03T09:59:58.123Z\",\"cardInfo\":{\"id\":\"6b1bc776c16d5af2aa4acc97\",\"productCode\":\"UAV7TYIJ\",\"maskCardNumber\":\"424242******9752\",\"cardModel\":\"Standard\",\"cardCurrency\":\"USD\"},\"status\":\"Settled\",\"fundsDirection\":\"Expenditure\",\"transactionType\":\"Consume\"}",
        "cardId": "6b1bc776c16d5af2aa4acc97",
        "status": "Failed",
        "retryCount": 8,
        "completedOn": null,
        "lastAttemptTime": "2026-12-03T10:10:05.123Z",
        "lastAttemptHttpStatusCode": 500,
        "canResend": true
      }
    ]
  }
}
```

#### 响应参数说明

| 参数名称 | 参数类型 | 中文名称 | 参数描述 |
|-------|--------|-------|------------------------------------------------------------------------------------------------------------------------|
| responseId | string | 响应ID | 响应Id，需调用方保存，用于排查调用遇到的问题 |
| hasError | boolean | 是否有错误 | 是否有错误发生 |
| errorCode | string | 错误码 | 错误代码 |
| errorMessage | string | 错误信息 | 错误信息 |
| data | object | 数据 | 分页查询结果数据 |
| ├─ pageCursor | string | 分页游标 | 下一页的分页游标，"None"表示已到最后一页 |
| ├─ pageSize | integer | 每页数量 | 每页返回的记录数 |
| └─ data | array[object] | 消息列表 | 消息记录列表，按消息创建时间倒序 |
| 　├─ id | string | 消息ID | 消息唯一标识，即 Webhook 推送报文中的 id |
| 　├─ type | string | 消息类型 | 即 Webhook 推送报文中的 type，取值见"消息类型说明" |
| 　├─ createdTime | datetime | 消息创建时间 | ISO 8601 UTC 时间字符串，即 Webhook 推送报文中的 createdTime |
| 　├─ data | string | 消息内容 | JSON 字符串，即 Webhook 推送报文中的 data。解析后为该类型的消息内容；验签时请直接使用该字符串，不要重新序列化 |
| 　├─ cardId | string | 卡ID | 消息关联的卡片ID；与具体卡片无关的消息（如账户余额变更）为 null |
| 　├─ status | string | 推送状态 | 取值见"推送状态说明" |
| 　├─ retryCount | integer | 失败次数 | 推送失败的次数，首次推送失败也计入 |
| 　├─ completedOn | datetime | 推送成功时间 | 推送成功的时间，未推送成功时为 null |
| 　├─ lastAttemptTime | datetime | 最近推送时间 | 最近一次向回调地址发起推送的时间；尚未向回调地址推送过时为 null |
| 　├─ lastAttemptHttpStatusCode | integer | 最近推送HTTP状态码 | 最近一次推送收到的 HTTP 状态码；尚未向回调地址推送过，或请求未收到响应（如超时、连接失败）时为 null |
| 　└─ canResend | boolean | 是否可重发 | 当前状态是否允许重发 |

#### 使用说明

1. **验签**：查询到的消息可用 Webhook 签名密钥验证，方式与 Webhook 推送相同——将 `id`、`type`、`createdTime`、`data`（字符串本身）与固定值 `1.0` 依次拼接后计算 HMAC-SHA256，结果为 Base64 字符串
2. **翻页**：翻页时请保持与其余查询条件不变（日期范围、卡ID、消息类型、推送状态），并把上一页响应的 `pageCursor` 原样拼接到请求地址
3. **时间口径**：所有日期时间均按 UTC 计算；需要查询更长时间范围时，请按不超过 31 天分段查询

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 400 | 请求参数错误 | 检查消息类型、推送状态取值是否正确 |
| 401 | 未授权  | 重新获取访问令牌 |

#### 业务错误码

HTTP 状态码为 200 且 `hasError` 为 `true` 时，`errorCode` 的可能取值：

| 错误码 | 错误说明 | 解决方案 |
|-----|-------|-------|
| api_notify_date_required | 未指定消息创建日期范围 | 同时传入 createdDateFrom 与 createdDateTo |
| api_notify_date_format_invalid | 日期格式无效 | 使用 yyyy-MM-dd 或 yyyy-MM-ddTHH:mm:ssZ 格式 |
| begin_time_greater_equal_then_end_time | 开始时间晚于结束时间 | 检查 createdDateFrom 与 createdDateTo 的先后顺序 |
| api_notify_date_range_too_large | 日期跨度超过限制 | 单次查询的日期跨度不能超过 31 天，请分段查询 |
| pagesize_over_range | 每页数量超过限制 | pageSize 不能超过 100 |
| api_notify_page_cursor_invalid | 分页游标无效 | 原样使用上一页响应返回的 pageCursor，并保持查询条件不变 |

---

### POST 重发 Webhook 消息

**接口地址：** POST /v1/webhook-messages/{id}/resend

**功能描述：** 按当前的 Webhook 配置（回调地址、签名密钥）重新推送指定消息。仅推送状态为 Completed、Failed、Error 的消息可重发

#### 请求参数

| 参数名称 | 参数位置 | 参数类型 | 是否必填 | 中文名称 | 参数描述 |
|------|------|------|------|-------|--------------------------|
| Authorization | header | string | 是 | 授权头 | Bearer {access_token} |
| id | path | string | 是 | 消息ID | 消息唯一标识，即查询接口返回的 id |

#### 请求示例

```bash
curl -X POST "https://test.cardepass.com/openapi/v1/webhook-messages/6b2fde85aa267f6e3667d077/resend" \
  -H "Authorization: Bearer your_access_token"
```

#### 响应示例

```json
{
  "responseId": "12345678-1234-1234-1234-123456789012",
  "hasError": false,
  "errorCode": "",
  "errorMessage": "",
  "data": {
    "id": "6b2fde85aa267f6e3667d077",
    "type": "CardPay",
    "createdTime": "2026-12-03T10:00:00.000Z",
    "data": "{\"id\":\"TRANS-8f3c1a2b9d7e4f60a1b2c3d4\",...}",
    "cardId": "6b1bc776c16d5af2aa4acc97",
    "status": "Init",
    "retryCount": 0,
    "completedOn": null,
    "lastAttemptTime": "2026-12-03T10:10:05.123Z",
    "lastAttemptHttpStatusCode": 500,
    "canResend": false
  }
}
```

#### 响应参数说明

`data` 为重置为待推送状态后的消息，字段含义与查询接口的响应参数一致。接口返回时 `status` 为 `Init`（待推送）

#### 使用说明

1. **幂等处理**：重发的消息内容与原消息完全相同（`id`、`type`、`createdTime`、`data` 均不变），请按消息 `id` 做幂等处理，避免重复处理业务
2. **异步处理**：重发为异步执行，接口返回只表示已受理。请稍后通过查询接口查看该消息的 `status`，变为 `Completed` 表示推送成功
3. **前置条件**：重发前请确保 Webhook 已启用，并已订阅该消息类型，否则接口返回错误
4. **推送地址**：消息会推送到当前配置的回调地址；推送未成功时系统会自动重试
5. **避免重复发起**：消息处于 `Init`、`Pending` 状态时不能再次重发，请等待本次推送结束

#### 状态码说明

| 状态码 | 说明   | 解决方案     |
|-----|------|----------|
| 200 | 成功   | 请求处理成功   |
| 401 | 未授权  | 重新获取访问令牌 |
| 404 | 请求的资源不存在 | 检查接口路径是否正确 |

#### 业务错误码

HTTP 状态码为 200 且 `hasError` 为 `true` 时，`errorCode` 的可能取值：

| 错误码 | 错误说明 | 解决方案 |
|-----|-------|-------|
| api_notify_not_found | 消息不存在或无权访问 | 通过查询接口确认消息ID是否正确、是否属于当前客户 |
| api_notify_cannot_retry | 消息当前状态不允许重发 | 仅 Completed、Failed、Error 状态可重发；待推送、推送中、已取消的消息不能重发 |
| api_notify_resend_webhook_unavailable | Webhook未启用或未订阅该消息类型 | 先启用 Webhook 并订阅该消息类型，再重发 |

---

## 错误码说明

#### 通用错误码

| 错误码 | HTTP状态码 | 错误说明      | 解决方案          |
|-----|---------|-----------|---------------|
| 401 | 401     | 访问令牌无效或过期 | 重新获取访问令牌      |
| 403 | 403     | 权限不足      | 检查账户权限或联系管理员  |
| 404 | 404     | 请求的资源不存在  | 检查请求的资源ID是否正确 |
| 400 | 400     | 请求参数错误    | 检查请求参数格式和内容   |
| 429 | 429     | 请求频率超限    | 降低请求频率或等待后重试  |
| 500 | 500     | 服务器内部错误   | 稍后重试或联系技术支持   |

---

## 最佳实践

#### 认证管理

1. **令牌缓存**：访问令牌有效期为1小时，建议在客户端缓存令牌，避免频繁获取
2. **令牌刷新**：在令牌过期前主动刷新，避免API调用中断
3. **安全存储**：客户端凭据应安全存储，不要硬编码在代码中

#### 错误处理

1. **重试机制**：对于5xx错误和网络超时，实现指数退避重试
2. **错误日志**：记录完整的错误响应，包括responseId用于问题追踪
3. **业务异常**：根据业务错误码实现相应的处理逻辑

#### 分页查询

1. **合理分页**：建议PageSize不超过100，避免单次请求数据量过大
2. **时间范围**：查询时间范围不建议超过3个月
3. **索引使用**：使用cardId等索引字段提高查询效率
4. **Webhook 消息**：单次查询的日期跨度不能超过 31 天；翻页时保持查询条件不变并原样回传 pageCursor

#### 幂等性

1. **客户订单号**：使用有意义的客户订单号确保操作幂等性
2. **状态检查**：在重要操作前先查询当前状态
3. **避免重复**：对于创建类操作，确保客户订单号唯一性

#### Webhook 消息

1. **幂等处理**：无论消息来自 Webhook 推送、查询还是重发，都按消息 `id` 做幂等处理
2. **失败补偿**：定时通过查询接口核对推送状态为 `Failed` 的消息，处理完后调用重发接口

---

## 版本历史

| 版本号  | 发布日期       | 更新内容 |
|------|------------|------|
| v1.6 | 2026-12-29 | 新增 Webhook 消息管理模块：GET /v1/webhook-messages 按创建日期范围与卡ID分页查询 Webhook 消息；POST /v1/webhook-messages/{id}/resend 重发指定消息 |
| v1.5 | 2026-12-22 | GET /v1/cards/{cardId} 响应新增 mccWhitelist 与 mccWhitelistVersion，用于返回卡当前已生效的 MCC 白名单及版本 |
| v1.4 | 2025-12-10 | 权限控制优化：1）新增 allowUpdateLimit 权限属性；2）基于卡模式的权限控制（标准卡不允许修改限额，共享余额卡不允许充值和提现）；3）修正共享卡开卡和修改限额接口的总限额字段说明（maxCreditAmount 为必填字段，必须为整数且 >= 1） |
| v1.0 | 2025-06-26 | 第一版  |
| v1.1 | 2025-08-18 | 主要增加了产品相关权限说明，例如是否允许开卡，是否允许充值等权限  |
| v1.2 | 2025-09-05 | 新增交易管理模块，添加GET /v1/transactions接口用于分页查询交易流水 |
| v1.3 | 2025-09-05 | 修正GET /v1/orders/standard接口文档：将orderType参数标记为必填，增加使用orderNo和customerOrderNo查询的curl示例 |
---

**文档最后更新时间**: 2026-12-29
**文档版本**: v1.6
**API版本**: v1
**生成方式**: 基于OpenAPI规范(swagger.json)自动生成

© 2025 Cardepass.com. All rights reserved.







