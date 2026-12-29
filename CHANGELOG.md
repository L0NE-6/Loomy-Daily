# 更新日志

## v1.1.0（2026-12-29）

- 每日签到改用 Loomy 2.0 工作区接口：`GET /api/workspace/auth/points-summary` 读
  `data.dailyCheckIn.status`，未签时 `POST /api/workspace/points/daily-check-in`
  （body `{"businessDate": "YYYY-MM-DD"}`，北京时间）并回读确认 `status=claimed` 且业务日一致。
- 旧接口 `loomyad /api/v1/points/first-login` 已失效（返回成功但积分不到账、`dailyCheckIn`
  仍为 `false`），不再调用。
- 请求带 `Authorization: Bearer` + `token` + `x-loomy-client: loomy-desktop/2.0.2`；不需要网页会话 Cookie。
- 需要人机验证（`FREE_REWARD_VERIFICATION_REQUIRED` / `verificationId` / `captchaId`）时如实失败，
  不当作已签到；登录态失效（401/403、`100002`）抛出登录失效。
- 新增 5 条签到回归（已签跳过、签到回读、验证码、业务日不一致、会话失效），全量 11 项测试通过。

## v1.0.4（2026-11-12）

- 新手任务领取后重新读取任务清单，不再只信任 complete 接口回执。
- 只有任务 `done=false -> true` 且 earned 增量匹配时才计为确认成功。
- 无状态变化记为 pending，回读失败或积分增量不足记为 unconfirmed，不写入虚假的结清结果。
- 批量领取和单条 `--claim` 均改用 before GET → POST → after GET；新增 6 项回归，全部通过。

## v1.0.3（2026-11-04）

- 文档发行版：同步首屏使用边界、反收费/反搬运声明、`NOTICE.md`、微信/支付宝赞赏码防诈骗提醒与六语导航。
- Release 完整包现在包含最新 README、NOTICE、docs 与图片资产；签到/领取主逻辑未变更，脚本版本仍为 `v1.0.2`。
- 验证：Markdown 渲染、相对链接、二维码资产与发布包清单检查通过；本版未使用真实账号执行签到。

## v1.0.2（2026-10-10）

- 新增：`--tasks` 查看任务清单与进度、`--claim KEY` 单独领取某一项、`--refresh` 忽略本地结算记录强制实查。
- 新增：8 项一次性任务全部结清后写入本机结算快照（`loomy_onboarding.json`，只存任务进度与不可逆的 session 指纹），之后默认不再重复查询。
- 优化：任务按分组展示；「此前已完成」的幂等结果单独标注，避免误报重复加分。

## v1.0.1（2026-10-09）

- Actions 工作流默认改为**仅手动触发**：上游仓库不再空跑定时任务。
- fork 后如需定时，取消 `.github/workflows/daily.yml` 里 `schedule:` 的注释即可。
- README 同步补充 fork 启用定时的说明。

## v1.0.0（2026-10-09）

- 首个公开版本
- 首个版本：Loomy 每日积分刷新 + 新手任务领取 + 短信验证码登录工具，支持多账号。

> 每个版本单独发布 Release，历史版本保留可下载。
