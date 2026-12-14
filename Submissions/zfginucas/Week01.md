# Week01｜智能合约调用与状态变化

提交者：Xlen（`zfginucas`）

## 一、实验目的

比较只读模拟和实际交易对状态的影响，区分外层交易发起者与内层合约调用者，并核对交易回滚后的状态、事件和费用。

## 二、实验环境与部署

- 本地 EVM 测试链；使用测试账户，不使用主网或真实资金。
- 部署 StateBox，再以其地址为构造参数部署 Caller。下文以 A 指代发起交易的测试账户。

## 三、实验记录

本地运行后核对了状态和日志，与下表记录一致。未列本机交易哈希。

| 操作 | value | lastCaller | 交易状态与日志 |
|---|---:|---|---|
| 部署后读取 | 0 | 零地址 | 初始状态 |
| 用 `eth_call` 模拟 `write(7)` 再回读 | 0 | 零地址 | 无入块交易 |
| A 发送 `StateBox.write(7)` | 7 | A | `status=1`；StateBox 发出 `ValueChanged(A, 0, 7)` |
| A 发送 `Caller.forward(9)` | 9 | Caller | `status=1`；StateBox 发出 `ValueChanged(Caller, 7, 9)` |
| A 发送 `Caller.forward(13)` | 9 | Caller | 入块后回滚，`status=0`，日志 0 条 |

费用计算（对照实验回执）：`gasUsed = 25283`，`effectiveGasPrice = 1588912995 wei`，两者相乘为 **40,172,487,252,585 wei**（0.000040172487252585 本地测试 ETH）。具体费用随每次运行的回执而定。

## 四、作业回答

1. **模拟执行和实际发送，为什么不一样？** `eth_call` 可以模拟会写状态的函数，但不会把结果写回链上。初始值为 0 时，模拟写 7 后回读仍应为 0；实际交易入块并成功执行后，回读才应为 7。
2. **跨合约调用的 `from`、`to`、`lastCaller` 分别是什么？** 外层交易由 A 发给 Caller；Caller 再调用 StateBox，所以 StateBox 内部的 `msg.sender` 是 Caller，`lastCaller` 也记录 Caller。
3. **为什么回滚了还付费？** 对已入块的失败交易，回滚撤销的是写入和事件，不会消除已消耗的 gas。对照回执的计算见上表下方；本机实际费用同样按回执中的两个字段计算。若交易在预估阶段就未发出，则不能当成已入块的回滚交易，也没有相应交易费用。

## 附录：合约源码（课程实验实现）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

contract StateBox {
    uint256 public value;
    address public lastCaller;
    event ValueChanged(address indexed caller, uint256 oldValue, uint256 newValue);
    function write(uint256 next) external {
        require(next != 13, "13 not allowed");
        uint256 previous = value;
        value = next;
        lastCaller = msg.sender;
        emit ValueChanged(msg.sender, previous, next);
    }
}
contract Caller {
    StateBox private immutable box;
    constructor(StateBox target) { box = target; }
    function forward(uint256 next) external { box.write(next); }
}
```
