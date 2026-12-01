# UPSTREAM-SYNC · 上游同步手册

> 放置位置：`docs/UPSTREAM-SYNC.md`。
> 远端约定：`origin` = 我们自己的公开 fork（quiet-lzjin）；`upstream` = s1dashu/quiet-md。
> 触发：上游每次发版（出现新 tag）。执行者：agent 按本手册操作，人复核结果。
> 前置动作：先读根目录 `CUSTOMISATIONS.md`。

## 同步步骤

0. `git fetch upstream --tags`；记下当前对齐版本和新 tag
1. 读上游 release note（`docs/releases/<新版本>.md`），列出新增/变更/删除的功能
2. **对照 CUSTOMISATIONS.md 逐条判定**：
   - 上游已有同款 → 删我们的分支，台账标「已并入上游」
   - 上游部分有 → 把我们的改动缩小到差异部分
   - 上游没有 → 进第 3 步
3. 对保留的功能分支：`git rebase` 到新 tag → 修冲突 → 跑该功能的测试
4. 全量门禁：`cargo test --release`、clippy 零告警、DocxXML fixture 字节级往返
5. 合入 `our` 整合分支 → 真机冒烟（用临时库，`QUIET_MD_HOME` 指向临时目录）
6. 更新台账：最后对齐版本、上游对照状态
7. 汇报四件事：被上游吸收的功能（已删）、保留的功能、冲突处置、验证结果

## 判定原则

- 上游有同款：直接用上游的，**不犹豫**
- 上游部分有：只保留差异部分，重写为最小补丁
- 冲突解决成本高且功能价值低：放弃该功能，台账记录原因

## 验证清单（每次同步逐项打勾）

- [ ] cargo test --release 全绿；编辑器改动加跑 `FDL_FUZZ_SEEDS=2000 random_edits`
- [ ] `crates/core/tests/fixtures/all-blocks.xml` 字节级往返
- [ ] Markdown 导出/导入（含行间公式、表注、justify 降级）
- [ ] CLI `quiet-lzjin`：`capabilities`、block JSON 读写与实现一致
- [ ] `skills/quiet-lzjin/SKILL.md` 与实现一致（格式说明、命令名 `quiet-lzjin`）
- [ ] 真机：7 件功能逐项冒烟（对照 `quiet-rebuild-survey.md` 的行为清单）

## 同步记录

| 日期 | 上游版本 | 结果摘要 | 冲突/放弃 | 备忘 |
|---|---|---|---|---|
| 2026-12-01 | v0.2.1 | 基线建立 | — | 重建起点 |
