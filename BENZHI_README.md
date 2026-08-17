# BENZHI_README

## 项目说明

- 项目：vance1028/cedarcrest-11
- 项目用途：连锁金店总部每日闭店后统一重估黄金饰品挂牌价并核对库存的自动化 CLI 工具。它读取当日国际基准金价、各门店销售与以旧换新明细、在库 饰品台账三份输入，按配置的计价规则先做预演，输出每件饰品的建 议挂牌价、毛利变化与异常清单；预演通过后批量生成各门店次日调价 单与盘点任务。
- Go 工具链：`golang:1.26`
- 前端工具链：无

## 标准构建、运行和测试命令

进入容器后执行：

```bash
# 编译
cd '/app' && GOTOOLCHAIN=local go build ./...

# 启动
cd '/app' && GOTOOLCHAIN=local go run ./cmd/goldpricer

# 测试
cd '/app' && GOTOOLCHAIN=local go test ./...
```

## Docker 构建和进入容器

```bash
chmod +x build_benzhi_docker.sh
./build_benzhi_docker.sh benzhi-task-176-amd64 linux/amd64
./build_benzhi_docker.sh benzhi-task-176-arm64 linux/arm64
docker run -it benzhi-task-176-amd64:latest
docker run -it --platform linux/arm64 benzhi-task-176-arm64:latest
```

## 题目验证命令

1. 预期退出码 0：`go test ./internal/pricing -run "^TestPriceComputation$" -count=1`
2. 预期退出码 0：`go test -buildvcs=false -count=1 ./...`
3. 预期退出码 0：`GOTOOLCHAIN=local go build -buildvcs=false ./... && GOTOOLCHAIN=local go vet ./...`

## Bug 复现

Bug 现象、触发步骤和完整错误信息见 `BUG_REPRO.md`。
