# Token 名称服务

>UXGK 链的主要功能是用来管理 ERC20 规范的 Token 资产，我们讲避免链上出现重名的 Token,名称服务用来为即将部署的 Token 注册名字和符号，
>
>例如 `name = tether , symbol = usdt` 的 Token 在部署之前，需要先在名称服务上注册 name & symbol ，然后才有权部署 usdt token 

## 使用说明

服务以合约形式存在，主要对外提供注册和查询功能；

* 合约地址：`0x0000000000000000000000000000000000000222`

### reg 注册接口

向合约发送交易, `txData = hex("reg,{name},{symbol}")` ，需满足如下约定：

* 注册费 `99uxgk`
* name 不能超过 20byte , 只允许字母和数字组合, 不区分大小写
* symbol 不能超过 12byte , 只允许字母和数字组合, 不区分大小写

__例如：想要注册名称为 `Hello` 符号为 `World` 的 Token 可以发送如下交易__

```golang
//hex("reg,Hello,World") = "0x7265672c48656c6c6f2c576f726c64"
tx = {
    from:owner, 
    to:"0x0000000000000000000000000000000000000222",
    value:web3.toWei(99),
    data:"0x7265672c48656c6c6f2c576f726c64"
}
eth.sendTranscantion(tx)
```




### whois 查询接口

向合约发送查询请求需满足如下约定

直接调用 `eth_call` 接口 `data = hex("whois,{name},{symbol}")`

__例如：查询 name=Hello symbol=World 的注册信息__

* input

```json
// hex("whois, Hello,World") = "0x77686f69732c48656c6c6f2c576f726c64"
{
  "jsonrpc": "2.0",
  "method": "eth_call",
  "params": [
    {
      "to": "0x0000000000000000000000000000000000000222",
      "data": "0x77686f69732c48656c6c6f2c576f726c64"
    },
    "pending"
  ],
  "id": 1
}
```

* output

```json
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "0x000000000000000000000000bf1736a65f8beadd71b321be585fd883503fdeaa000000000000000000000000143084accd6472ad502b59c3197f9ed5f797b966"
}
```
返回值 `result` 为 `64byte` , 前 `32byte` 是 `owner` 地址的, 后 `32byte` 是绑定的 `erc20` 地址，因为地址是 `20byte`，所以在左侧补 `12` 个 `0`，解析时需要注意，新注册的名称和符号后 `32byte` 都是 `0` 表示没有绑定

### bind 绑定接口

部署 erc20 合约时，使用了正确的 name 和 symbol 时，绑定关系会自动建立，

绑定费 `100uxgk` 会在绑定成功时自动扣除.
