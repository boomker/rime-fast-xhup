# 原生可学习预测配置

配置日期：2026-12-09。需要加载当前版本的可学习预测插件；只有旧版静态预测插件时，这些学习、场景和日期功能不会生效。

## 配置入口

`flyhe_fast.custom.yaml`、`flypy_xhfast.custom.yaml` 共用 `prediction.yaml` 的 `predictor` 节点。修改共享文件后手动重新部署即可。两个中文方案默认开启「联想」，并增加「通用 / 聊天 / 办公 / 编程」四档场景；英文方案和反查辅助方案保持原配置。

迁移时携带方案及原有资源，并带齐 `prediction.yaml`、两个方案的 `.custom.yaml`、`calendar.yaml`、`custom_predict_rules.yaml`、`predict.db`。已有用户库、规则库和同步目录继续使用，无需删除或重建。预测处理器已在 `key_binder` 之前，译码器已接入；不需要额外挂载预测 Lua。

## 默认功能与参数

| 功能 | 当前配置 |
| --- | --- |
| 用户学习 | `db: predict.userdb`，两个中文方案共用 |
| 静态回退 | `fallback_db: predict.db`；少于 `min_candidates: 3` 项时尝试补足，不保证一定有 3 项 |
| 规则 | `rule_db: predict_rule.db`，启用内置规则并加载原有 `custom_predict_rules.yaml` |
| 连续预测 | `max_iterations: 0`，不限轮数；改成正数可限制，达到上限后输入 `ee` 续触发 |
| 候选数量 | `max_candidates: 0`，不额外限制总数，菜单按各方案的 `page_size` 分页 |
| 上下文 | `max_context_commits: 2`，支持两段前文拼接、链式记录及最后一段回退 |
| 提交间隔 | `max_commit_interval_seconds: 10`，超时截断关联；0 或负值关闭时间限制 |
| 近期学习 | `recent_learning_seconds: 7200`，近期提升窗口，不是记录保留期 |
| 用户规则排序 | `user_rule_priority: auto`；也可选 `high`、`low` |
| 删除标记 | `garbage_expire_days: 0`，永久保留；正数表示导出时清理超期删除标记的天数 |
| 日期预测 | `enable_calendar_prediction: true`，启用每日星期、当日节气及节日名 |
| 内置规则和日历 | `enable_builtin_rules: true`、`inherit_calendar: true` |

`Esc`、退格或额外取消键 `'` 可收起预测；也可在方案菜单关闭「联想」。`ee` 只用于达到连续预测上限后的续触发，空闲时仍按正常编码处理。删除当前预测候选可使用客户端的删除用户词操作（通常为 `Shift+Delete`）；重新手动提交对应词可以再次学习。

## 场景与规则

优先顺序：客户端 `client_app` 应用匹配 → 手动场景开关 → 通用。默认 Telegram / WeChat / QQ 属于聊天，Lark 属于办公，Codex 属于编程；匹配忽略 ASCII 大小写。前端没有提供 `client_app` 时使用手动开关。插件不会自行读取前台应用。

`inherit_defaults: true` 保留内置场景关键词；`keywords: {}` 不覆盖它们。为某场景填列表会替换该场景的关键词，`[]` 禁用该场景的关键词。默认 `fallback: general`；若需要历史关键词推断，改成 `keywords`，并将 `options/general` 改为 `""`，菜单停在通用。否则手动通用选项会先于关键词回退命中。`history_commits: 6` 和 `ascii_heuristic: true` 供关键词回退使用；`enabled: false` 关闭自动应用与关键词识别，手动场景开关仍有效。

各场景可继承通用学习数据，通用不会反向读取专属场景学习数据。原有 `custom_predict_rules.yaml` 的规则与候选保留，可在其 `patch/rules/+` 列表继续添加：

```yaml
    - trigger: 提交
      candidates: [git commit, git push]
      scenes: [programming]
      match_type: exact
      priority: 200
```

规则还支持 `prefix`、`suffix`、`contains` 匹配，`hour_min` / `hour_max` 时段、`weekday` 星期、`tag` 标签、`month_day_start` / `month_day_end` 日期范围。更多外部规则文件可加入共享配置的 `predict_trigger_rules/rules` 列表。

## 日期与混合文本

整体提交“今天是”，或在有效间隔内分两次提交“今天”“是”，会预测当天星期，以及日历中的当日节气和节日；该日期结果优先于旧学习中的错误星期。星期每天自动计算，无需逐条规则。

`calendar.yaml` 保留原有年度数据，本次未核对或重算日期。`solar_terms` 支持 `MM-DD` 和优先级更高的 `YYYY-MM-DD`；固定月日不保证每年精确。`holidays` 使用年度日期，农历节日需按年维护；固定公历节日可用 `recurring_holidays` 的 `MM-DD` 标签列表。日历除直接日期候选外，也为标签规则和节日模板提供条件。

中英混合查询自动尝试常见 ASCII 大小写和中英边界空格变体：已有 `Android平台 → 的` 学习时，`Android 平台`、`android 平台` 也可命中；`iOS` 等原有大小写在空格变体中保留。英文内部空格仍有意义，`New York平台` 不等同于 `NewYork平台`。这是查询兼容，无需额外配置，也不会为普通学习写入别名记录。

## 同步与手动验证

客户端同步时自动处理 `predict.userdb.txt` 和 `predict_context.userdb.txt`。前者保存旧式无场景文本记录；后者保存带场景的 `scene_query` 和保留提交边界的 `context_chain`。同一个数据库键不会同时导出到两份文件，命中相同候选不会重复显示或累加学习次数。删除混合文本候选会对查询变体写入删除标记，正常学习仍保留原始文本。

本次仅调整配置，未运行部署或输入验证。请手动重新部署后依次检查联想开关、连续预测、四档场景、两段学习、日期候选、中英混合变体、删除后重新学习和同步；有状态操作前可自行备份现有用户库。
