---
outline: deep
---

# Reply as Another Agent

<Badge type="info" text="Fluent Support Core" /> <Badge type="tip" text="Since 2.5.3" />

## Overview

An agent can send a reply in another agent's name. The customer sees that agent's name, photo and signature. The team still sees who really sent it, in the ticket thread and the activity log.

Only a reply that is sent right away can use another name. Internal notes, drafts and scheduled replies cannot.

---

## Who can use it

The sender needs all three permissions:

- Reply as Another Agent (`fst_reply_as_agent`)
- Manage Others Tickets (`fst_manage_other_tickets`)
- Assign Agents (`fst_assign_agents`)

Without the last two, `fst_reply_as_agent` is dropped from the agent's permissions. Check it in PHP with `FluentSupport\App\Modules\PermissionManager::canReplyAsAgent()`.

The chosen agent must be able to open the ticket and to reply on it themselves.

---

## REST Endpoints

Both routes are under `fluent-support/v2/tickets`.

| Method | Route | Purpose |
|---|---|---|
| GET | `/{ticket_id}/reply-as-agents` | Agents this ticket can be replied as |
| POST | `/{ticket_id}/responses` | Create a reply. Send `reply_as_agent_id` to use another agent's name |

`GET reply-as-agents` returns `agents`, each with `id`, `full_name`, `photo`, `title` and `is_assigned`.

AI agents use the same `reply_as_agent_id` parameter on the MCP `reply-to-ticket` tool. See the [MCP Module](/modules/mcp).

---

## How it is stored

- `fs_conversations.person_id` is the agent the customer sees.
- The real sender's ID is saved as `replied_by` in the conversation's settings (`fs_meta`, `object_type` `response`, key `settings`).

```php
$conversation = \FluentSupport\App\Models\Conversation::find($responseId);

$conversation->person_id;  // the agent the customer sees
$conversation->senderId(); // the agent who sent it; the same ID for a normal reply
```

When you call `senderId()` on many rows, eager-load `ccinfo` first. Never show the sender to the customer.

---

## Hooks

These actions pass the real sender as an extra last argument, `$sender`. For a normal reply it is the same person as `$person`.

- `fluent_support/response_added_by_agent`: `$response, $ticket, $person, $sender`
- `fluent_support/ticket_closed`: `$ticket, $person, $sender`
- `fluent_support/ticket_closed_by_agent`: `$ticket, $person, $sender`

```php
add_action('fluent_support/response_added_by_agent', function ($response, $ticket, $person, $sender = null) {
    // Before 2.5.3 there is no fourth argument
    $writtenBy = $sender ?: $person;

    my_plugin_count_reply($writtenBy->id);
}, 10, 4);
```

Callbacks that accept fewer arguments keep working, but credit the agent the customer sees. See the [Action Hooks reference](/hooks/actions/).

The agent whose name was used gets a `replied_as_agent` [internal notification](/modules/internal-notifications).
