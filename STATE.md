# Sip TT 源码备份

## 已定

基于 joeseesun/sip 的 daddfb4。长文双语修复在 f727dfc，已单独提交给上游 [PR #7](https://github.com/joeseesun/sip/pull/7)。保留每次 48 段的上限，按顺序翻译并显示后续批次。

本分支额外使用 Sip TT 名称和 local.sip.bilingual 标识，独立存储，去掉官方更新源配置，跳过首次导入 SubCast 数据。仅备份源码，不分发应用。

## 验证和待定

NSH 0.9.0 最小测试工程的 3 组双语测试通过。独立版 nsh check 通过，有编译警告。已停止打包和完整工程内的测试，未验证安装、真实翻译和界面。官方是否采纳以 PR 状态为准。

## 下一步

优先跟进官方发布。如需重建，先按 CONTRIBUTING.md 准备隔离环境。若图标依赖同时解析到 nsh-core 0.9 和 0.10，在首次构建生成工作区后运行以下命令再检查。

```sh
cargo update --manifest-path .nsh/rust-describe/Cargo.toml -p nsh-core@0.10.0 --precise 0.9.0
nsh check
nsh test tests/Bilingual.test.ts
```

合入新版前先确认上游是否已有等效修复。独立版设置只留在备份分支。
