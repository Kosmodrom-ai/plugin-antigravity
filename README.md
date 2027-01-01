# Kosmodrom plugin for Google Antigravity

Connects Antigravity to [Kosmodrom](https://www.kosmodrom.ai/en/), a task tracker for product teams, through the
Kosmodrom MCP server. The agent shows your work queue, reads and updates tasks, bugs and features, answers team chats,
works with meetings, and reads the code of the repositories connected to Kosmodrom.

Everything happens on behalf of the signed-in user and within their permissions. Deleting data and releasing versions
happen only at your explicit request.

Try asking:

- What is in my Kosmodrom work queue?
- Take my most urgent Kosmodrom task and start working on it.
- Which messages in Kosmodrom are waiting for my reply?

## Install

```sh
agy plugin install https://github.com/Kosmodrom-ai/plugin-antigravity
```

Then sign in: open `/plugin`, expand `kosmodrom` under **Installed** and choose **Sign in**. The browser opens the
Kosmodrom page where you allow access. In the Antigravity App the plugin is under **Plugins > Installed**, its sign-in is
there too.

## Sign in with a personal token

For a server without a browser there is a separate plugin in the same repository:

```sh
agy plugin install https://github.com/Kosmodrom-ai/plugin-antigravity/tree/main/plugins/kosmodrom-token
```

Turn `kosmodrom-token` on in `/plugin` or in **Plugins > Installed**: Antigravity asks for the token. Issue it in your
Kosmodrom profile, **AI Agents** tab. The `read` scope is enough to look around, add `write` to create and move tasks.
You can revoke the token in the profile at any time.

Keep only one of the two plugins on: they give the same tools.

| Plugin | Server | Sign-in |
| --- | --- | --- |
| `kosmodrom` | `https://mcp.kosmodrom.ai` | OAuth in the browser |
| `kosmodrom-token` | `https://mcp-pat.kosmodrom.ai` | Personal access token |

They are separate because Antigravity keeps a plugin that asks for a value off until the value is entered: in one plugin
the token would block the OAuth sign-in.

## What is inside

- **MCP server** with tools for the queue, tasks, bugs, features, chats, meetings, worklogs and code context. The full list
  is in the [documentation](https://www.kosmodrom.ai/en/mcp/).
- **Cards** for the queue, a task, a feature, unanswered messages and a meeting, in clients that show MCP Apps.
- **Skill** `/kosmodrom-tasks`: how to take a task, work on it and hand it over.

## Data and privacy

The plugin has no code, hooks or telemetry: it tells Antigravity the address of the Kosmodrom server and adds one skill.
Your data goes to Kosmodrom only in the tool calls the agent makes. Your instructions and local rules take precedence over
the conventions that come from Kosmodrom. Antigravity keeps the sign-in and the token. See the [privacy policy](https://www.kosmodrom.ai/en/privacy/),
[terms](https://www.kosmodrom.ai/en/terms/) and [support](https://www.kosmodrom.ai/en/support/).

## Moving from Gemini CLI

This plugin replaces the [Kosmodrom extension for Gemini CLI](https://github.com/Kosmodrom-ai/plugin-gemini), which is no
longer supported. Install the plugin and sign in again.

## Other Kosmodrom plugins

[Grok Build (formerly Cursor)](https://github.com/Kosmodrom-ai/plugin-cursor),
[VS Code and Copilot CLI](https://github.com/Kosmodrom-ai/plugin-vscode),
[Kimi Code](https://github.com/Kosmodrom-ai/plugin-kimi-code),
[Claude Code](https://github.com/Kosmodrom-ai/plugin-claude-code),
[ChatGPT](https://github.com/Kosmodrom-ai/plugin-chatgpt).

## License

[MIT](LICENSE)

---

## Кратко по-русски

Плагин Космодрома для Google Antigravity: очередь работ, задачи, ошибки, фичи, чаты, совещания и код — от вашего имени и
в пределах ваших прав.

```sh
agy plugin install https://github.com/Kosmodrom-ai/plugin-antigravity
```

После установки откройте `/plugin`, раскройте `kosmodrom` в **Installed** и выберите **Sign in**: в браузере откроется
страница Космодрома, где вы разрешите доступ.

Вход по персональному токену, например на сервере без браузера, — отдельный плагин:

```sh
agy plugin install https://github.com/Kosmodrom-ai/plugin-antigravity/tree/main/plugins/kosmodrom-token
```

Включите `kosmodrom-token` в `/plugin` и введите токен из профиля Космодрома, вкладка **AI Агенты**. Держите включённым
только один из двух плагинов: инструменты у них одни и те же.

Плагин заменяет расширение для Gemini CLI, оно больше не поддерживается.
