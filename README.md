# 社区体测复核后的运动课程接续

## 本地资料服务

资料使用模拟编号、组织和时点，供合作方在本机联调。它们记录各方分别报告的事实。准备 Node.js 22.23.4 与 npm 后，可直接运行：

```sh
npm ci --offline
npm test
npm run sources
```

默认在本机 8040 端口读取演练资料，环境变量 `PORT` 可更改监听端口。
`GET /feeds` 返回资料名称清单，`GET /feeds/资料名` 返回对应原始记录的 JSON 数组。所有资料也可直接从 `samples` 读取。
测试检查资料与读取接口、来源记录之间的关联和原始记录内容。

## 资料约定

observations 用 instrument 与 observed_at 对应校准复核通报，用 report 关联签发；grade_receipts 中 grade 是项目允许的参与级别，独立于数值。scope 取 grade_only 或 measurements，分别允许访问级别摘要或同时访问测量值。sessions 的 seats 是可接纳人数，grade_required 为接受的级别。class_activity 为教练事实，迟到补传保留 attended_at 和 posted_at。course_passes 给出每人当期总次数。reservations 的 expiry 为接收方已留位的到期时间，claimed 是实际接受，不等于签到。grade_replacements 关联确认要替换的旧签发。
原始资料的空值以 JSON null 表示，编号按各表的来源解释。除另有说明外，带时区的时间戳按实际时点比较。

- `observations` 包含 `id`、`resident`、`station`、`instrument`、`report`、`observed_at`、`measurement`。
- `grade_receipts` 包含 `id`、`resident`、`report`、`grade`、`valid_until`、`standard`。
- `quality_notice` 包含 `id`、`instrument`、`from`、`to`、`notice_at`。
- `referrals` 包含 `id`、`resident`、`from_station`、`to_station`、`scope`、`request_at`。
- `sessions` 包含 `id`、`station`、`grade_required`、`seats`、`starts_at`。
- `class_activity` 包含 `id`、`session`、`resident`、`event`、`attended_at`、`posted_at`。
- `course_passes` 包含 `id`、`resident`、`cycle`、`visits`。
- `reservations` 包含 `id`、`pass`、`session`、`status`、`expiry`。
- `grade_replacements` 包含 `id`、`old_grade`、`replacement`。
