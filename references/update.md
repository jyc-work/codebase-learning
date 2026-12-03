# Incremental learning
记录每个仓库上次已分析 SHA、当前 SHA、分支、工作树状态及文档依赖的路径。
使用 git rev-parse HEAD、git status --short、git diff --name-status OLD HEAD、git diff OLD HEAD -- <path> 等只读命令；OLD 必须来自真实快照。用 git merge-base --is-ancestor OLD HEAD 检查祖先关系；分叉时标明非线性历史并重新核验受影响模块。基线缺失则重新扫描。
按新增/修改/删除/重命名分类，追踪影响的接口、调用者、数据模型、测试、部署及文档；更新行号和 SHA。未提交改动单独分析，不混入提交差异。
输出变化摘要、值得学习的实现、兼容性风险、受影响文档、复习题。无变化则说明，不制造更新。不得自动 pull、checkout、commit 或 push。
