# Week01｜智能合约调用与状态变化

本记录为 AI 辅助实验：以下数据由助手在独立 Anvil 测试链跑出，不是我的亲手运行记录。地址、哈希及费用仅对应这次本地运行。复跑时地址和费用可能不同，应以本机回执为准。

## 实验环境

Anvil 本地链（chain ID 31337，Cancun）；Solidity 0.8.30；仅使用 Anvil 默认的本地测试账户，没有连接公网链、钱包或使用真币。

- 账户 A：`0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`
- StateBox：`0x5fbdb2315678afecb367f032d93f642f64180aa3`
- Caller：`0x9fe46736679d2d9a65f0992f2272de9f3c7fa6e0`
- 零地址：`0x0000000000000000000000000000000000000000`

## 观察记录

| 操作 | StateBox.value | StateBox.lastCaller | 回执和事件 |
| --- | ---: | --- | --- |
| 部署后 | 0 | 零地址 | 初始状态 |
| A 模拟 write(7) 后再次读取 | 0 | 零地址 | eth_call 返回 0x；没有链上回执 |
| A 实际调用 write(7) | 7 | A | status = 1；StateBox 发出 ValueChanged(A, 0, 7) |
| A 调用 Caller.forward(9) | 9 | Caller | status = 1；StateBox 发出 ValueChanged(Caller, 7, 9) |
| A 调用 Caller.forward(13)；显式给 gas 上限 200000 | 9 | Caller | status = 0；日志 0 条；交易已被收录 |

- write(7) 交易：`0x8a48796deb38575bb72b0a107107d6a2fdd3ebb0a5161e4e1ac9548c896d1463`
- forward(9) 交易：`0xe84c2904a842f2c0b5b8457ec68ebaedc5139851c59b3d8e2e6915849e066f63`
- forward(13) 交易：`0xcd69e55e56aac9e51d2178c75d99d49c779231e8591e36ed9744f65a2acee1bd`；区块 5；gasUsed = 25283；effectiveGasPrice = 1588912995 wei。
- 回滚交易费用：25283 × 1588912995 = **40172487252585 wei（0.000040172487252585 本地 ETH）**。

## 作业回答

1. **模拟与实际执行的区别？** 模拟可执行会写状态的函数，但结果不提交到链上，因此回读 value 仍然是 0，lastCaller 仍是零地址。实际交易由节点收录，成功后的状态写入生效：value 为 7、lastCaller 为 A。
2. **跨合约调用的 from、to 和 lastCaller？** 交易 from 是 A，to 是 Caller；StateBox 保存的 lastCaller 也是 Caller。交易层记录的是账户发送给哪个合约，内层 msg.sender 指当前调用帧的直接调用者。日志由 StateBox 发出，但日志记录的 caller 是 Caller。
3. **写 13 成功了吗？是否还付费？** 交易入块却失败（status = 0），错误一路传播回外层，StateBox 保持 value = 9、lastCaller = Caller，失败交易没留下事件。仍付了 40172487252585 wei 本地测试币：回滚撤销的是状态写入和日志，不会返还已消耗的执行资源。仅在本地模拟、没有入块的调用不收取这笔链上费用。

## 复跑要点

把代码保存为 Foundry 项目的 src/Lab.sol，运行 `forge build`；另开终端用 `anvil --host 127.0.0.1 --chain-id 31337 --hardfork cancun` 启动空白本地链。用 Forge 部署 StateBox，再用其地址作构造参数部署 Caller；全程使用默认本地账户，禁止用真实钱包。对同一个 StateBox 先用 `cast call` 模拟 `write(uint256) 7`，再用 `cast send` 实发；依次向 Caller 发 `forward(uint256) 9` 和 `forward(uint256) 13`。最后一笔显式传 `--gas-limit 200000` 绕开预估，工具如报告失败仍应保存哈希并查询 `cast receipt`。每步通过 `cast call` 回读 `value()(uint256)`、`lastCaller()(address)`。所有命令的 RPC 显式指向本地 Anvil。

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
