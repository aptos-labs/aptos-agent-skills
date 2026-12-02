# Aptos Move V2 形式化验证设计模式 (Formal Verification Patterns)

**Purpose:** 指导 AI 助手正确编写 Move 规约语言 (Move Specification Language, MSL)，利用 Move
Prover 进行合约的数学定理级安全验证。

**Target:** 生成并验证 Move V2 智能合约的 AI 助手与开发者。

---

## 概述 (Overview)

Move Prover 是 Move 语言最强大的安全特性之一。它与传统的“黑盒/白盒测试”不同，它通过静态分析与数学定理证明器（如 Z3
Solver），验证合约在**任意可能输入和任意可能全局状态下**，都绝对满足安全规约。

### 为什么需要形式化验证？

- **消除测试盲区**：单元测试只能覆盖预设的具体测试用例，而 Move Prover 覆盖无限的输入范围与全局状态空间。
- **确保数学不变量**：例如能够保证池子里的总资产永远与用户存入的总资产守恒，杜绝由于舍入或逻辑漏洞导致的“凭空造币”。
- **严格防范意外中止**：证明某些关键路径（例如紧急提款）在特定状态下必定成功，绝对不会因为中途意外触发 Assert 导致资金被锁死。

---

## 核心概念 (Core Concepts of MSL)

形式化验证通过在合约代码外部或内部编写 `spec` 块来实现。

```move
spec module {
    // 作用于整个模块的全局声明和全局不变量
}

spec fun_name {
    // 作用于特定函数的函数规约
}
```

### 常用 MSL 关键字

- `aborts_if <condition>`: 声明在满足 `<condition>`
  时，函数**必须**中止（Abort）。如果函数在不满足此条件时中止，或者满足此条件时没有中止，Prover 将报错。
- `aborts_if_with <error_code>`: 声明中止时抛出的具体错误码。
- `ensures <condition>`: 声明函数执行成功后，状态必须满足 `<condition>`。
- `requires <condition>`: 声明调用该函数前，前置条件必须满足 `<condition>`。
- `invariant <condition>`: 全局不变量，证明在任何状态转移前后，该条件永远为真。
- `global<T>(addr)`: 获取存储在地址 `addr` 处的 `T` 类型资源。
- `old(expr)`: 在 `ensures` 块中获取函数执行**前**该表达式的值（常用于增量校验，如余额变化）。

---

## 模式一：算术安全验证 (Arithmetic Safety)

**场景**：证明涉及代币数量、手续费率、乘除法比例等数学计算的函数不会意外发生上溢出、下溢出或被零除。

### 示例：安全的比例计算与溢出验证

```move
module my_addr::vault {
    /// 算术错误常量
    const E_OVERFLOW: u64 = 1;
    const E_ZERO_DIVISOR: u64 = 2;

    struct State has key {
        value: u64
    }

    /// 将当前值按比例放大：(value * numerator) / denominator
    public fun scale_value(value: u64, numerator: u64, denominator: u64): u64 {
        assert!(denominator > 0, E_ZERO_DIVISOR);
        // 校验溢出
        assert!(value <= 18446744073709551615 / numerator, E_OVERFLOW);

        (value * numerator) / denominator
    }

    // ================= SPECIFICATIONS =================
    spec scale_value {
        pragma aborts_as_mod_cause = true; // 确保只由于模块显式抛出的错误码中止

        // 1. 声明可能触发 Abort 的所有算术和逻辑边界条件
        aborts_if denominator == 0;
        aborts_if value * numerator > 18446744073709551615;

        // 2. 声明显式中止抛出的错误码
        aborts_if_with E_ZERO_DIVISOR when denominator == 0;
        aborts_if_with E_OVERFLOW when value * numerator > 18446744073709551615;

        // 3. 声明执行结果必满足的数学规律
        ensures result == (value * numerator) / denominator;
    }
}
```

---

## 模式二：全局状态守恒验证 (Global State Invariants)

**场景**：证明系统内代币的总额在转账、冲提等交易发生前后永远保持不变，或者资源状态转移严格符合单调递增等业务规则。

### 示例：多用户质押池的资产不变量

```move
module my_addr::staking {
    use std::signer;
    use aptos_framework::coin;
    use aptos_framework::aptos_coin::AptosCoin;

    struct StakingPool has key {
        total_staked: u64,
        // ... 其他配置
    }

    struct UserStake has key {
        amount: u64,
    }

    const E_NOT_ENOUGH_BALANCE: u64 = 1;

    /// 质押代币
    public fun stake(user: &signer, pool_addr: address, amount: u64) acquires StakingPool, UserStake {
        let user_addr = signer::address_of(user);

        // 扣除用户代币
        coin::transfer<AptosCoin>(user, pool_addr, amount);

        // 更新全局质押总量
        let pool = borrow_global_mut<StakingPool>(pool_addr);
        pool.total_staked = pool.total_staked + amount;

        // 更新用户本地质押账本
        if (!exists<UserStake>(user_addr)) {
            move_to(user, UserStake { amount });
        } else {
            let stake = borrow_global_mut<UserStake>(user_addr);
            stake.amount = stake.amount + amount;
        };
    }

    // ================= SPECIFICATIONS =================
    spec module {
        pragma verify = true;
    }

    spec stake {
        let user_addr = signer::address_of(user);

        // 声明前置依赖：如果质押，用户钱包余额必须充足
        let user_balance = coin::balance<AptosCoin>(user_addr);
        aborts_if user_balance < amount;
        aborts_if !exists<StakingPool>(pool_addr);

        // 声明执行成功后，全局质押总量和个人质押额均严格按照 amount 递增
        ensures global<StakingPool>(pool_addr).total_staked == old(global<StakingPool>(pool_addr).total_staked) + amount;
        ensures exists<UserStake>(user_addr) && global<UserStake>(user_addr).amount == (
            if (old(exists<UserStake>(user_addr))) {
                old(global<UserStake>(user_addr).amount) + amount
            } else {
                amount
            }
        );
    }
}
```

---

## 模式三：访问控制验证 (Access Control Specs)

**场景**：证明特权函数（如暂停协议、提取备用金）绝对无法被非管理员账户意外调用或通过伪造 signer 绕过。

### 示例：防越权与角色验证

```move
module my_addr::governance {
    use std::signer;

    struct ProtocolConfig has key {
        admin: address,
        is_paused: bool,
    }

    const E_NOT_ADMIN: u64 = 100;
    const E_CONFIG_NOT_FOUND: u64 = 101;

    /// 只有管理员才能暂停/启动协议
    public fun set_pause(admin: &signer, config_addr: address, new_status: bool) acquires ProtocolConfig {
        assert!(exists<ProtocolConfig>(config_addr), E_CONFIG_NOT_FOUND);

        let config = borrow_global_mut<ProtocolConfig>(config_addr);
        assert!(signer::address_of(admin) == config.admin, E_NOT_ADMIN);

        config.is_paused = new_status;
    }

    // ================= SPECIFICATIONS =================
    spec set_pause {
        let admin_addr = signer::address_of(admin);

        // 确保配置必须存在，否则必定 abort
        aborts_if !exists<ProtocolConfig>(config_addr);

        // 确保非管理员调用，必定 abort
        aborts_if global<ProtocolConfig>(config_addr).admin != admin_addr;

        // 证明只要函数顺利执行完毕，状态必定更新成功，且 admin 角色未被篡改
        ensures global<ProtocolConfig>(config_addr).is_paused == new_status;
        ensures global<ProtocolConfig>(config_addr).admin == old(global<ProtocolConfig>(config_addr).admin);
    }
}
```

---

## 反模式 (Anti-patterns - NEVER DO THIS)

### ❌ 忽略 Abort 条件导致漏报错误

```move
// ❌ WRONG: 仅用 aborts_if_with 指明部分错误码，却忽略了某些隐式触发中止的路径（如未初始化的全局状态）
spec get_balance {
    aborts_if_with E_ACCOUNT_NOT_FOUND when !exists<Account>(addr);
    // 隐藏的意外中断路径未声明，导致 Prover 报警或无法证明
}
```

**后果**：Prover 运行时可能会直接报错，无法完成全量数学证明，或者漏报由于条件缺失导致的真实系统死锁。

### ❌ 使用不完全的 Mock 模拟框架状态

```move
// ❌ DANGEROUS: 在 spec 中随意假设外部模块的状态（如 coin 余额变化）而不建立关联约束
spec my_transfer {
    // 仅假定 ensures true 却不去约束 coin::transfer 的具体转移后效果
}
```

**后果**：虽然本模块证明通过了，但是在与其他生态组件联合运行时可能会产生严重的资金漏洞风险。

---

## Prove 命令行工具与调试技巧

在进行形式化验证时，使用命令行启动 Prover：

```bash
# 1. 运行模块的全量形式化证明
aptos move prove

# 2. 仅证明特定模块或过滤特定属性
aptos move prove --filter module_name

# 3. 如果证明失败，查看反例 (Counterexample)
# Prover 会打印出一条执行路径，指出在何种输入值或状态下规则被打破
```

### 调试反例 (Debugging Counterexamples)

如果 Prover 报告证明失败，它会给出一个**反例值**，例如： `value = 18446744073709551615` `numerator = 2`

**诊断方法**：

1.  核对代码逻辑中是否在进行 `value * numerator` 时缺失了溢出保护断言。
2.  检查是否是在 Spec 中编写了不切实际的 `ensures` 规则（Spec 自身逻辑写错）。

---

## 形式化验证实施清单 (Checklist for Spec Implementation)

- [ ] 是否在涉及资产转移和充值提现（Pool Operations）的模块首部开启了全局验证模式？
- [ ] 所有可能发生 Abort 的情况（包含 `assert!`、溢出错误、越界借用）是否都列在了相应的 `aborts_if` 声明中？
- [ ] 重要的全局状态转移是否都书写了 `old(...)` 和新值的增量恒等式校验？
- [ ] 所有的入参，特别是涉及代币数量、手续费费率的变量，是否都经过了溢出保护形式化校验？
- [ ] 是否通过 `pragma aborts_as_mod_cause = true;` 限制了错误中止的触发源来自当前合约而非底层 runtime 注入？

---

### [For Future AI]

1.  **Key Assumptions**: The user is using Aptos CLI and the Z3 solver properly configured to run `aptos move prove`.
2.  **Edge Cases**: Be aware that complex generics and deep nested objects might sometimes timeout the Prover; recommend
    breaking logic down into helper functions with pure state if timeout occurs.
3.  **Core Syntax**: MSL in Move V2 has slight updates (e.g., cleaner references), ensure generated specs match this
    syntax.
