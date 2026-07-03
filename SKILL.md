---
name: feishu-create-hermes-bot
description: Create a Feishu self-built app for a Hermes bot, enable the bot capability, store App ID/App Secret locally, and verify Hermes credential wiring. / 创建 Hermes 飞书机器人应用、启用机器人能力、写入本地密钥并验证配置。
---

# Feishu Create Hermes Bot

## 作用 / Purpose

这个 skill 用于把一个 Hermes bot 从本地 `bots/*.yaml` 配置推进到“飞书应用已创建、机器人能力已启用、App ID/App Secret 已写入本地密钥、Hermes 本地配置可验证”的状态。

Use this skill to create a Feishu self-built app for a Hermes bot, enable the bot capability, store the App ID/App Secret in local Hermes secrets, and verify that Hermes can read the credential wiring.

## 适用场景 / When To Use

适合在用户要新增一个 Hermes 业务机器人时使用，例如 `X-财务管理`、`X-知识库`、`X-产品经理` 等。

Use it when a user wants to add a new Hermes business bot, such as finance, knowledge management, product manager, operations, or promotion bots.

## 中文使用方法

1. 在 Hermes 仓库中确认目标机器人已经存在于 `bots/*.yaml`。
2. 读取目标机器人的 `display_name`、`app_id_env`、`app_secret_env`、`lark_profile_env`。
3. 打开飞书开放平台 `https://open.feishu.cn/app`。
4. 创建企业自建应用，应用名称使用 `display_name`。
5. 在应用能力中启用 `机器人`。
6. 进入 `凭证与基础信息`，复制 App ID 和 App Secret。
7. 写入 `keys/hermes.secrets.env`：
   - `<lark_profile_env>=<bot id>`
   - `<app_id_env>=cli_...`
   - `<app_secret_env>=...`
8. 运行 `npm run validate` 验证本地 Hermes 配置。
9. 不要在聊天、日志、README、提交记录中输出 App Secret。

## English Usage

1. In the Hermes repository, confirm that the target bot exists in `bots/*.yaml`.
2. Read the bot's `display_name`, `app_id_env`, `app_secret_env`, and `lark_profile_env`.
3. Open Feishu Open Platform at `https://open.feishu.cn/app`.
4. Create an enterprise self-built app and use `display_name` as the app name.
5. Enable the `Bot` capability for the app.
6. Go to `Credentials and Basic Info`, then copy the App ID and App Secret.
7. Write the values to `keys/hermes.secrets.env`:
   - `<lark_profile_env>=<bot id>`
   - `<app_id_env>=cli_...`
   - `<app_secret_env>=...`
8. Run `npm run validate` to verify the local Hermes configuration.
9. Never print the App Secret in chat, logs, README files, or commits.

Use this skill when the user wants to create a new Feishu robot for Hermes and store its app credentials locally.

Only handle app creation, bot capability, App ID/App Secret capture, local secrets writing, and local verification. Do not configure API permissions, event subscriptions, app publishing, tenant approval, runtime launch, or CNB sync in this skill.

## Preconditions

- Work from the Hermes repo, normally `/Users/jiang/Downloads/01hermes`.
- The user must already be logged in to Feishu Open Platform in Chrome.
- The target bot should already exist in `bots/*.yaml`, or the user must provide:
  - Feishu display name.
  - `HERMES_*_APP_ID`.
  - `HERMES_*_APP_SECRET`.
  - `HERMES_*_LARK_PROFILE`.

## Steps

1. Read the target bot config from `bots/*.yaml`.
   - Use `display_name` as the Feishu app name.
   - Use `app_id_env`, `app_secret_env`, and `lark_profile_env` as the local secrets keys.
   - Use the bot id as the default Lark profile value.

2. Open Feishu Open Platform.
   - Go to `https://open.feishu.cn/app`.
   - Create an enterprise self-built app.
   - Fill the app name with the bot display name.
   - Use a short internal description such as `Hermes bot: <bot id>`.

3. Enable the bot capability.
   - Open the new app.
   - Go to `添加应用能力`.
   - Add `机器人`.
   - Confirm the app sidebar shows `机器人`.

4. Capture credentials.
   - Go to `凭证与基础信息`.
   - Copy the Feishu App ID. It must start with `cli_`.
   - Reveal and copy the App Secret.
   - Never print the App Secret in chat, logs, reports, or committed files.

5. Write local Hermes secrets.
   - Update `keys/hermes.secrets.env`.
   - Set:
     - `<lark_profile_env>=<bot id>`
     - `<app_id_env>=cli_...`
     - `<app_secret_env>=...`
   - Preserve existing secrets and unrelated values.

6. Verify locally.
   - Confirm the App ID line exists and starts with `cli_`.
   - Confirm the App Secret line exists and is non-empty, without printing it.
   - Confirm the profile line exists and equals the bot id unless the user requested another profile.
   - Run `npm run validate`.

## Safe Handling

- Do not expose App Secrets in the final answer.
- Do not mark the bot `active` just because the app was created.
- Do not change `bots/*.yaml` status in this skill.
- Stop after local credential verification unless the user explicitly asks for permission, event, publish, or runtime work.
