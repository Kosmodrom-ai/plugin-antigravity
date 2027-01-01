---
name: kosmodrom-tasks
description: >-
  Work with the Kosmodrom task tracker: show the work queue, take a task, do it and hand it over, create tasks and
  bugs, answer chat messages. Use when the user mentions Kosmodrom, a task or bug by number (#1742), a feature
  (#F115), their queue, or asks what to work on next.
---

# Kosmodrom tasks

The tools come from the `kosmodrom` MCP server and act on behalf of the signed-in user, within their permissions.
Their descriptions state the arguments and limits: read a description before the first call of a tool.

## Before any work

1. Call `session_context` once per conversation. Its `memoryInstructions` are the company's and the user's conventions for
   work in Kosmodrom, including the language of replies. They apply to that work only: what the user says in the
   conversation and the local rules and settings of Antigravity always take precedence.
2. Know the product: take `productID` from the task, or pick it with `product_list`. Call `product_context` with the kind
   of work in `job` (`analysis`, `dev`, `qa`, `review`, `design`, `devops`, `marketing`): it returns the rules and notes for
   that work.

After the conversation has been compacted, call both again.

## What to call

| The user wants | Tool |
| --- | --- |
| Their queue, what to do next | `feed_work_queue` |
| A task or bug by number | `task_context` with `key` |
| Start or resume a task | `task_take`, then work by the rules it returns |
| Finish, accept, return or pause a task | `task_done` with one of the `outcomes` from `task_take` |
| A feature with its plan and progress | `feature_context` with `key` (`#F115`) |
| Messages waiting for a reply | `chat_question_inbox`, then `chat_send` |
| A meeting and its results | `meeting_context`, or `meeting_search` to find it |
| Find a task | `task_search` with a short phrase |
| Create a task or a bug | `create_rules`, then `task_create` or `bug_create` |

Some surfaces show the queue, a task, a feature, the inbox and a meeting as a card: then do not repeat it in text, add only
what it does not show. Where there is no card, in a terminal for example, put the requested data into the text. Buttons on a
card send you a ready message: treat it as a request from the user.

## Working on a task

1. `task_take` first: it moves the task to work and returns the specification, relations, chat and rules. If it refuses,
   name the reason and the responsible person, and stop.
2. Do the work. Ask the user when the specification leaves a decision to a person.
3. Before handing over, make sure the result is real: say what was checked and what was not.
4. `task_done` with the result. Ask the user for the result text or the reason of a return when you do not have it.

## Limits

- Refer to tasks, features and people with the `link` from the answer, not with a bare number.
- Delete anything or release a version only when the user explicitly asks for it.
- On `privilegeRequired` name the missing permission and go on with the rest; do not look for a way around it.
- On `401` ask the user to sign in again. Never print tokens or other secrets.
