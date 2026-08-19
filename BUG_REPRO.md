# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

请修复以下问题：创建机器人任务时，如果请求中的任务计划和机器人分别真实存在、但机器人属于另一个任务计划，接口仍写入机器人任务，后续任务计划进度和报告出现归属矛盾。

期望行为：创建操作应拒绝任务计划与机器人不匹配的输入，且数据库中不能留下机器人任务或审计记录。

请只修改必要的生产代码，不得新增、删除或修改测试文件，不得跳过测试或放宽断言。

修复后请确保相关既有功能不受影响。

## 含 Bug 版本

- 仓库：vance1028/humanoidforge-01
- 仓库地址：https://github.com/vance1028/humanoidforge-01.git
- parent SHA：56a747988c4c6b5f969c28ac34d56e12975e7635

## 复现步骤

```bash
git clone -- https://github.com/vance1028/humanoidforge-01.git bug-repro
cd bug-repro
git checkout --detach 56a747988c4c6b5f969c28ac34d56e12975e7635
go test ./internal/integration -run "^TestRobotTaskRejectsRobotUnitFromAnotherMission$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestRobotTaskRejectsRobotUnitFromAnotherMission$" -count=1 -v
=== RUN   TestRobotTaskRejectsRobotUnitFromAnotherMission
    business_contract_test.go:155: error=<nil>
--- FAIL: TestRobotTaskRejectsRobotUnitFromAnotherMission (0.22s)
FAIL
FAIL	personal-robot-control/internal/integration	0.228s
FAIL

```

stderr：

```text
warning: internal/integration/business_contract_test.go has type 100755, expected 100644
warning: internal/integration/business_contract_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestRobotTaskRejectsRobotUnitFromAnotherMission$" -count=1 -v
=== RUN   TestRobotTaskRejectsRobotUnitFromAnotherMission
    business_contract_test.go:155: error=<nil>
--- FAIL: TestRobotTaskRejectsRobotUnitFromAnotherMission (0.35s)
FAIL
FAIL	personal-robot-control/internal/integration	0.516s
FAIL

```

stderr：

```text
warning: internal/integration/business_contract_test.go has type 100755, expected 100644
warning: internal/integration/business_contract_test.go has type 100755, expected 100644

```

## 通过条件

修复后，创建操作应拒绝任务计划与机器人不匹配的输入，且数据库中不能留下机器人任务或审计记录。
定向验证 go test ./internal/integration -run '^TestRobotTaskRejectsRobotUnitFromAnotherMission$' -count=1 -v 必须通过，相关包测试、go test ./... -count=1、go vet ./... 和 go build ./... 必须通过。
不得删除或跳过公开测试、降低断言强度或绕过目标业务逻辑。
