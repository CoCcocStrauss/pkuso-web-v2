# PKUSO Assistant · 乐团排练助手

北京大学学生交响乐团的排练协作工具。团员可以在微信里确认排练时间、查找分谱和请假，管理成员可以安排场地、发布通知、按声部核对出勤。

## 在微信里找到「PKUSO 助手」

1. 打开微信，点击右上角的搜索图标。
2. 输入 **PKUSO 助手**，在搜索结果中选择「小程序」。
3. 打开同名小程序。使用过一次后，也可以在微信聊天列表下拉，从最近使用的小程序中找到它。

> **Web 版仅限乐团管理成员访问。** 团员请使用微信小程序。本仓库保存 Web 版代码，小程序源码不在这里。

## 一次排练怎么安排

| 环节 | 团员 | 管理成员 |
| --- | --- | --- |
| 排练前 | 查看时间、地点和曲目 | 预约排练室，发布排练通知 |
| 准备分谱 | 按曲目找到自己声部的谱子 | 核对各声部的排练安排 |
| 时间有冲突 | 提交请假申请，查看处理进度 | 按声部查看缺席情况，协调替补 |

## 合作开发

[**@CoCcocStrauss**](https://github.com/CoCcocStrauss) 负责产品设计与开发。Web 版由 [**@DWangSE**](https://github.com/DWangSE) 共同开发，参与了代码重构、排练室预约、公告发布和深色模式等工作。见 [合作开发记录](https://github.com/CoCcocStrauss/pkuso-web-v2/pull/2)。

## Web 版开发

项目使用 Next.js、TypeScript、Tailwind CSS 和 Supabase。

```bash
npm ci
npm run dev
```

本地开发需要独立的 Supabase 测试项目。将 `NEXT_PUBLIC_SUPABASE_URL` 和 `NEXT_PUBLIC_SUPABASE_ANON_KEY` 写入 `.env.local`。需要服务端管理操作或邮件通知时，分别配置 `SUPABASE_SERVICE_ROLE_KEY` 和 `RESEND_API_KEY`。请勿将密钥或团员数据提交到仓库。

[早期原型](https://github.com/CoCcocStrauss/orchestra-web) · [Web v1](https://github.com/CoCcocStrauss/pkuso-web-v1)
