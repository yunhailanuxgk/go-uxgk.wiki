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

### bind 绑定接口
