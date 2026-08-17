# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

建议售价等于税前价格，尽管价格明细中已经计算出了税额，最终售价仍未包含配置的税率。请修复建议售价计算，并保持材料、工费、品牌溢价和毛利明细不变。

## 含 Bug 版本

- 仓库：vance1028/cedarcrest-11
- 仓库地址：https://github.com/vance1028/cedarcrest-11.git
- parent SHA：b4fd7d8e513c5d448025bba0bd701fdd6a9ec76d

## 复现步骤

```bash
git clone -- https://github.com/vance1028/cedarcrest-11.git bug-repro
cd bug-repro
git checkout --detach b4fd7d8e513c5d448025bba0bd701fdd6a9ec76d
go test ./internal/pricing -run "^TestPriceComputation$" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/pricing -run "^TestPriceComputation$" -count=1
--- FAIL: TestPriceComputation (0.00s)
    pricing_test.go:39: suggested = 7810 want 8825.3
FAIL
FAIL	github.com/goldchain/pricer/internal/pricing	0.001s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/pricing -run "^TestPriceComputation$" -count=1
--- FAIL: TestPriceComputation (0.01s)
    pricing_test.go:39: suggested = 7810 want 8825.3
FAIL
FAIL	github.com/goldchain/pricer/internal/pricing	0.138s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试证明建议售价等于税前价格加税，价格明细和毛利计算保持一致；相关包、全量测试、构建和 vet 通过。
