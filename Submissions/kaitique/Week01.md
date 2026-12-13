# PKUBA 区块链共学｜第 1 周实验记录：智能合约调用与状态变化

## 0. 实验环境与基础信息

- **工具版本**：Foundry `1.5.1-stable`（`forge` / `anvil` / `cast`），Solc `0.8.33`
- **本地开发链**：`anvil --port 8545`（`chain-id = 31337`，RPC：`http://127.0.0.1:8545`）
- **账户 A（Anvil 默认测试账户 #0，仅限本地实验）**：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`

---

## 1. 编写并部署 `StateBox`

### 合约代码（`src/StateBox.sol`）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract StateBox {
    uint256 public value;
    address public lastCaller;

    event ValueChanged(address indexed caller, uint256 oldValue, uint256 newValue);

    function write(uint256 next) external {
        require(next != 13, "Cannot write 13");

        uint256 oldValue = value;
        value = next;
        lastCaller = msg.sender;

        emit ValueChanged(msg.sender, oldValue, next);
    }
}
```

### 部署与初始状态核对

- **部署地址（`StateBox`）**：`0x5FbDB2315678afecb367f032d93F642f64180aa3`
- **部署交易哈希**：`0x6d02fc6b9baa8ad32a229d7c671d8974f0658d44ffe2ae490d4d12712624944c`
- **初始状态查询**：
  - `StateBox.value()` = `0`
  - `StateBox.lastCaller()` = `0x0000000000000000000000000000000000000000`

---

## 2. 实验一：`eth_call` 模拟调用 vs 实际交易写入 7

### 2.1 通过 `eth_call` 模拟 `StateBox.write(7)`

执行命令：
```bash
cast call 0x5FbDB2315678afecb367f032d93F642f64180aa3 "write(uint256)" 7 \
  --from 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 \
  --rpc-url http://127.0.0.1:8545
```

观察结果：
- 返回值：`0x`（模拟执行成功，无 revert）
- 再次读取链上状态：
  - `StateBox.value()` = `0`（未变化）
  - `StateBox.lastCaller()` = `0x0000000000000000000000000000000000000000`（未变化）

### 2.2 发送实际交易执行 `StateBox.write(7)`

执行命令：
```bash
cast send 0x5FbDB2315678afecb367f032d93F642f64180aa3 "write(uint256)" 7 \
  --private-key <Account_A_PK> \
  --rpc-url http://127.0.0.1:8545
```

观察结果：
- **交易哈希**：`0xf7b973440b9743a73c973f9b20bbd3081dd0a1662e689d5e325e5f7dcabd43fe`
- **再次读取链上状态**：
  - `StateBox.value()` = `7`
  - `StateBox.lastCaller()` = `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
- **交易回执关键字段**：
  - `blockNumber`：`2`
  - `status`：`1 (success)`
  - `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
  - `to`：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（`StateBox`）
  - `gasUsed`：`67846`
  - `effectiveGasPrice`：`876992735` wei
  - `logs`：产生 1 条 `ValueChanged` 日志
    - 发出者 `address`：`0x5fbdb2315678afecb367f032d93f642f64180aa3`（`StateBox`）
    - `topics[1]`（indexed `caller`）：`0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`（账户 A）
    - `data`（`oldValue`, `newValue`）：`0` → `7`

---

## 3. 实验二：通过 `Caller` 跨合约写入 9

保持原来的 `StateBox`（`0x5FbDB2315678afecb367f032d93F642f64180aa3`）不变，编写并部署 `Caller` 合约：

### 合约代码（`src/Caller.sol`）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {StateBox} from "./StateBox.sol";

contract Caller {
    StateBox public immutable STATE_BOX;

    constructor(address _stateBox) {
        STATE_BOX = StateBox(_stateBox);
    }

    function forward(uint256 next) external {
        STATE_BOX.write(next);
    }
}
```

### 部署与调用记录

- **`Caller` 部署地址**：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`
- **账户 A 发送交易调用 `Caller.forward(9)`**：
  - **交易哈希**：`0xfdd32899986d7e57b18c1748e2d7e839828055b0b7bd295a79c6e814ea33ba2c`
  - **区块号**：`4`，`status`：`1 (success)`，`gasUsed`：`37014`，`effectiveGasPrice`：`673112839` wei

### 状态与回执核对

| 核对项 | 观察结果 | 说明 |
| --- | --- | --- |
| `StateBox.value` | `9` | 已成功从 `7` 更新为 `9` |
| `StateBox.lastCaller` | `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` | 是 **`Caller` 合约地址**，不是账户 A |
| 交易发起者（`from`） | `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266` | 签名发送交易的外部账户 **账户 A** |
| 交易目标（`to`） | `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` | 交易直接发往的 **`Caller` 合约** |
| 事件发出者（`logs[0].address`） | `0x5fbdb2315678afecb367f032d93f642f64180aa3` | 真正执行 `emit ValueChanged` 的 **`StateBox` 合约** |
| 事件内记录的 `caller`（`topics[1]`） | `0x9fe46736679d2d9a65f0992f2272de9f3c7fa6e0` | `Caller` 合约地址，与 `lastCaller` 一致；`data` 为 `7` → `9` |

---

## 4. 实验三：通过 `Caller.forward(13)` 触发回滚

执行命令（显式指定 `--gas-limit 200000` 绕过本地估算失败拦截，使交易真正广播并被区块收录）：
```bash
cast send 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0 "forward(uint256)" 13 \
  --gas-limit 200000 \
  --private-key <Account_A_PK> \
  --rpc-url http://127.0.0.1:8545
```

### 核对结果

- **交易哈希**：`0x0bf5936c8e145e7e1a51e8af9b40514365461a3896dcbb3bdfc1a5942a60bb9b`（区块号 `5`）
- **合约状态是否变化**：**没有变化**
  - `StateBox.value()` 仍为 `9`
  - `StateBox.lastCaller()` 仍为 `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`
- **交易回执 `status`**：`0 (failed)`，回滚原因 `Cannot write 13`
- **是否存在本次写入事件**：**不存在**，`logs` 为空数组 `[]`
- **本次交易的实际费用**：
  - `gasUsed` = `25283`
  - `effectiveGasPrice` = `589181356` wei
  - 计算公式：
    ```text
    交易费用 = 25283 × 589181356 = 14896272223748 wei = 0.000014896272223748 ETH
    ```
  - **账户余额差额交叉验证**：
    - 交易前账户 A 余额：`9999999528686807722233` wei
    - 交易后账户 A 余额：`9999999513790535498485` wei
    - 实际扣减：`14896272223748` wei（与 `gasUsed × effectiveGasPrice` 完全一致）

---

## 5. 作业问答

### 1. 我们模拟执行和实际发交易时，`value` 的变化有什么不同？为什么？

- **不同之处**：使用 `eth_call` 模拟执行 `StateBox.write(7)` 后，链上的 `value` 仍保持 `0`（`lastCaller` 也保持零地址）；而通过 `cast send` 发送真实交易并被区块打包后，链上的 `value` 变为 `7`（`lastCaller` 变为账户 A）。
- **原因**：`eth_call` 只是让本地/RPC 节点在当前区块状态快照上**离线试跑** EVM 字节码，用来预演返回值或检查是否会报错，并不会签名广播、不会被打包进区块，所有状态修改在调用结束后直接丢弃；而真实交易经过私钥签名、广播、出块并达成共识，只有被区块收录且执行成功（`status = 1`）的交易，才会永久更新链上状态树并写入事件日志。

### 2. 实验二里，我们看到的交易 `from`、`to` 和 `StateBox` 记录的 `lastCaller` 分别是什么？为什么？

- **三者的值**：
  - 交易 `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（**账户 A**）
  - 交易 `to`：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（**`Caller` 合约**）
  - `StateBox.lastCaller`：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（**`Caller` 合约**）
- **原因**：这笔交易包含两层调用——第一层是外部账户 A 直接调用 `Caller.forward(9)`，因此交易层面的发起者 `from` 是账户 A、目标地址 `to` 是 `Caller`；第二层是 `Caller` 在内部发起对 `StateBox.write(9)` 的合约调用。在 Solidity/EVM 中，`msg.sender` 始终代表**当前这一层调用的直接调用者**，而不是整笔交易的最初发起者（`tx.origin`）。对 `StateBox` 来说，直接调用它的是 `Caller` 合约，所以 `lastCaller = msg.sender` 记录的是 `Caller` 的地址；同时 `emit ValueChanged` 是在 `StateBox` 执行上下文中发出的，因此事件日志的 `address` 是 `StateBox`。

### 3. 实验三里，我们看到合约状态变了吗？交易成功了吗？实际付了多少？为什么交易失败了还要付费？

- **状态与结果**：`StateBox` 的状态**没有变化**（`value` 仍为 `9`，`lastCaller` 仍为 `Caller` 地址）；交易**失败了**（回执 `status = 0`，`logs = []`）。
- **实际费用**：本次交易消耗 `gasUsed = 25283`，单价 `effectiveGasPrice = 589181356` wei，实际支付 **`14896272223748` wei**（即 **`0.000014896272223748` ETH**），与账户 A 余额前后差额完全吻合。
- **为什么失败还要付费**：即使交易在执行中途触发 `revert`，导致所有状态变更和事件日志被回滚，但这笔交易依然经历了签名校验、网络广播、区块收录，并且全网验证节点已经真实地执行了回滚前的所有 EVM 指令（从 `Caller.forward` 到 `StateBox.write` 中的 `require` 判断），消耗了计算、带宽与区块空间资源。按已消耗的 gas 收费一方面补偿了节点资源消耗，另一方面也防止攻击者零成本批量发送必败交易对区块链网络发起拒绝服务（DoS）攻击。

---

## 6. 选做：通过 `forwardTwice(11, 13)` 验证交易原子性

保持原 `StateBox`（`0x5FbDB2315678afecb367f032d93F642f64180aa3`）不变，部署新增了 `forwardTwice(uint256 a, uint256 b)` 的 `CallerV2` 合约：

```solidity
function forwardTwice(uint256 a, uint256 b) external {
    STATE_BOX.write(a);
    STATE_BOX.write(b);
}
```

- **`CallerV2` 地址**：`0x5FC8d32690cc91D4c39d9d3abcBD16989F875707`
- **调用 `CallerV2.forwardTwice(11, 13)`（`--gas-limit 200000`）**：
  - 交易哈希：`0xce4510ba0eab9bc552d8911df9a7c8b79621c1b3f4660298640a36205510b63b`（区块号 `7`）
  - `status`：`0 (failed)`，`revertReason`：`Cannot write 13`
  - `logs`：`[]`（**空数组**，第一次写入 `11` 时发出的 `ValueChanged` 事件也被一并撤销）
  - `StateBox.value()`：仍为 `9`（没有变成 `11`）
  - `StateBox.lastCaller()`：仍为旧 `Caller`（`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`，没有变成 `CallerV2`）
  - `gasUsed`：`38535`（高于实验三的 `25283`，直观印证了第一次 `write(11)` 确实在 EVM 中执行过，但因第二次 `write(13)` 回滚并向上传播，整笔交易按**原子性（Atomicity）**全部回滚，要么全成功，要么全撤销）。
