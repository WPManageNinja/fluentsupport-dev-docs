<explain-block title="fluent_support_ticket_create_validation_rules">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve validation rules for ticket and modify it.

**Parameters**

- '$rules' (array) Validation rules for ticket

**Usage**

```php
add_filter('fluent_support/ticket_create_validation_rules', function ($rules) {
    // ...do something
    return $rules;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_create_validation_rules', $rules)`

This filter is located in <br>
`fluent-support/app/Http/Requests/TicketRequest.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_create_validation_messages">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve validation messages for a ticket and modify it.

**Parameters**

- '$messages' (array) Validation messages for a ticket

**Usage**

```php
add_filter('fluent_support/ticket_create_validation_messages', function ($messages) {
    // ...do something
    return $messages;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_create_validation_messages', $messages)`

This filter is located in <br>
`fluent-support/app/Http/Requests/TicketRequest.php`
</div>
</explain-block>

<explain-block title="fluent_support_customer_ticket_priorities">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve customer ticket priority list and modify it.

**Parameters**

- '$priorities' (array) Customer ticket priority list

**Usage**

```php
add_filter('fluent_support/customer_ticket_priorities', function ($priorities) {
    // ...do something
    return $priorities;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/customer_ticket_priorities', [
            'normal'   => __('Normal', 'fluent-support'),
            'medium'   => __('Medium', 'fluent-support'),
            'critical' => __('Critical', 'fluent-support')
        ])`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_admin_ticket_priorities">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve admin ticket priority list and modify it.

**Parameters**

- '$priorities' (array) Admin ticket priority list

**Usage**

```php
add_filter('fluent_support/admin_ticket_priorities', function ($priorities) {
    // ...do something
    return $priorities;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/admin_ticket_priorities', [
            'normal'   => __('Normal', 'fluent-support'),
            'medium'   => __('Medium', 'fluent-support'),
            'critical' => __('Critical', 'fluent-support')
        ])`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>

</explain-block>

<explain-block title="fluent_support_ticket_status_groups">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve ticket status groups and modify it.

**Parameters**

- '$statusGroups' (array) Ticket status groups

**Usage**

```php
add_filter('fluent_support/ticket_status_groups', function ($statusGroups) {
    // ...do something
    return $statusGroups;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_status_groups', [
            'open'   => ['new', 'active'],
            'active' => ['active'],
            'closed' => ['closed'],
            'new'    => ['new'],
            'all'    => []
        ])`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_changeable_ticket_statuses">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve changeable ticket status groups and modify it.

**Parameters**

- '$ticketStatus' (array) Changeable ticket status groups

**Usage**

```php
add_filter('fluent_support/changeable_ticket_statuses', function ($ticketStatus) {
    // ...do something
    return $ticketStatus;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/changeable_ticket_statuses', $ticketStatus)`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_statuses">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve ticket statuses and modify it.

**Parameters**

- '$ticketStatuses' (array) Ticket statuses

**Usage**

```php
add_filter('fluent_support/ticket_statuses', function ($ticketStatuses) {
    // ...do something
    return $ticketStatuses;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_statuses', [
            'new'    => __('New', 'fluent-support'),
            'active' => __('Active', 'fluent-support'),
            'closed' => __('Closed', 'fluent-support'),
        ])`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_accepted_ticket_mimes">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve accepted mimes and modify it.

**Parameters**

- '$mimes' (array) Accepted mimes

**Usage**

```php
add_filter('fluent_support/accepted_ticket_mimes', function ($mimes) {
    // ...do something
    return $mimes;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/accepted_ticket_mimes', $mimes)`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_mime_groups">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve mime groups and modify it.

**Parameters**

- '$mimeGroups' (array) Mime groups

**Usage**

```php
add_filter('fluent_support/mime_groups', function ($mimeGroups) {
    // ...do something
    return $mimeGroups;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/mime_groups', $mimeGroups)`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_portal_base_url">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve portal base url and modify it.

**Parameters**

- '$baseUrl' (string) Portal base url

**Usage**

```php
add_filter('fluent_support/portal_base_url', function ($baseUrl) {
    // ...do something
    return $baseUrl;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/portal_base_url', $baseUrl)`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_can_user_add_tags_to_customer">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve user can add tags permission and  modify it.

**Parameters**

- '$canAddTags' (boolean) User can add tags or not permission

**Usage**

```php
add_filter('fluent_support/can_user_add_tags_to_customer', function ($canAddTags) {
    // ...do something
    return $canAddTags;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/can_user_add_tags_to_customer', $canAddTags)`

This filter is located in <br>
`fluent-support/app/Services/FluentCRMServices.php`,<br>
`fluent-support/app/Services/Helper.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_field_render">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve custom fields data and modify it.

**Parameters**

- '$value' (string) Custom fields value
- '$scope' (string) Specifies whether it is for admin or public use
- '$ticket' (object) Since 2.5.1: the ticket the value belongs to, so you can check the value against its customer

**Note:** `$fieldType` represents the type of custom field, whether it is a text field, number field, etc.

**Usage**

```php
add_filter('fluent_support/custom_field_render_' . $fieldType , function ($value, $scope, $ticket = null) {
    // ...do something
    return $value;
}, 10, 3);
```

**Reference**

`apply_filters('fluent_support/custom_field_render_' . $fieldType, $value, $scope, $ticket)`

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_custom_fields">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve the ticket custom fields and modify them. Core returns an empty array; Fluent Support Pro fills it with the custom fields configured in the ticket form (`CustomFieldsService::getFieldLabels('admin')`). The result is used in the admin app, the ticket model, the Fluent Forms feed integration and the Pro Slack, Telegram and Discord notifications.

Since 2.5.3, Fluent Support Pro also reads these definitions when an agent saves a value: for select, radio, checkbox and integration fields, a choice that is not offered is dropped. When an agent edits an existing ticket, a choice already saved on it is kept.

**Parameters**

- '$customFields' (array) Ticket custom fields, keyed by field slug

**Usage**

```php
add_filter('fluent_support/ticket_custom_fields', function ($customFields) {
    // ...do something
    return $customFields;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_custom_fields', [])`

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`,<br>
`fluent-support/app/Hooks/Handlers/Menu.php`,<br>
`fluent-support/app/Services/Integrations/FluentForm/FeedIntegration.php`,<br>
`fluent-support-pro/app/Services/Integrations/Slack/SlackNotification.php`,<br>
`fluent-support-pro/app/Services/Integrations/Telegram/TelegramNotification.php`,<br>
`fluent-support-pro/app/Services/Integrations/Discord/DiscordNotification.php`
</div>
</explain-block>

<explain-block title="fluent_support_disabled_ticket_fields">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve disable ticket fields and modify it.

**Parameters**

- '$fields' (array) Disable ticket fields

**Usage**

```php
add_filter('fluent_support/disabled_ticket_fields', function ($fields) {
    // ...do something
    return $fields;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/disabled_ticket_fields', [])`

This filter is located in <br>
`fluent-support-pro/app/Hooks/filters.php`,<br>
`fluent-support/app/Http/Controllers/UploaderController.php`,<br>
`fluent-support/app/Services/CustomerPortalService.php`,<br>
`fluent-support/app/Services/Tickets/TicketService.php`
</div>

</explain-block>

<explain-block title="fluent_support_create_ticket_data">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve ticket and customer data and modify it.

Since 2.5.3, a REST request cannot set the ticket columns the plugin fills itself, such as the ticket number or status: they are removed before this filter runs. A callback can still set them. Keys that are not ticket columns, such as `custom_fields` or your own fields, still arrive.

**Parameters**

- '$ticketData' (array) Ticket data
- 'customer' (object) Customer data

**Usage**

```php
add_filter('fluent_support/create_ticket_data', function ($ticketData, $customer) {
    // ...do something
    return $ticketData;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/create_ticket_data', $ticketData, $customer)`

This filter is located in <br>
`fluent-support/app/Services/Tickets/TicketService.php`

</div>
</explain-block>

<explain-block title="fluent_support_agent_ticket_custom_data">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change or drop the custom field values an agent sends with a new ticket, before the ticket is created (since 2.5.3). Fluent Support Pro uses it to drop choices that are not in the field's list. For values a customer submits, use [`fluent_support/portal_ticket_custom_data`](#fluent_support_portal_ticket_custom_data).

It runs only when the request has custom field values.

**Parameters**

- '$customFields' (array) Submitted values keyed by custom field slug
- '$customer' (object) The customer the ticket is created for

**Usage**

```php
add_filter('fluent_support/agent_ticket_custom_data', function ($customFields, $customer) {
    // Don't let agents set this field by hand
    unset($customFields['license_key']);
    return $customFields;
}, 20, 2);
```

**Reference**

`apply_filters('fluent_support/agent_ticket_custom_data', (array) $ticketData['custom_fields'], $customer)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_field_required_before_ticket_create">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change the validation rules for a ticket a customer submits from the customer portal. Add a rule to make a field required, or remove one. Fluent Support Pro uses it to require the custom fields marked as required.

**Parameters**

- '$dataRules' (array) Validation rules, with two keys:
  - 'required_fields' (array) Field name => rule. Default `['title' => 'required', 'content' => 'required']`. Custom fields use `custom_data.{slug}`
  - 'error_messages' (array) `{field}.{rule}` => message shown when the rule fails

**Usage**

```php
add_filter('fluent_support/custom_field_required_before_ticket_create', function ($dataRules) {
    $dataRules['required_fields']['client_priority'] = 'required';
    $dataRules['error_messages']['client_priority.required'] = __('Please choose a priority', 'my-plugin');
    return $dataRules;
}, 10, 1);
```

**Reference**

`$this->app->applyCustomFilters('custom_field_required_before_ticket_create', $dataRules)`

The plugin adds the `fluent_support/` prefix, so hook into `fluent_support/custom_field_required_before_ticket_create`.

This filter is located in <br>
`fluent-support/app/Http/Controllers/CustomerPortalController.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_field_required_by_conditions_before_ticket_create">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change the validation rules for a portal ticket based on what the customer submitted, for example to require a field only for one product. It runs after `fluent_support/custom_field_required_before_ticket_create` and the product requirement setting. Fluent Support Pro uses it to drop required custom fields whose display conditions do not match.

**Parameters**

- '$data' (array) Rules and submitted values:
  - 'required_fields' (array) Field name => rule
  - 'error_messages' (array) `{field}.{rule}` => message
  - 'custom_data' (array) Submitted custom field values, keyed by slug (sanitized)
  - 'default_data' (array) Submitted `ticket_title` and `ticket_content`, plus `ticket_product_id` and `ticket_client_priority` when sent

Only `required_fields` and `error_messages` are used from the returned array. If both are missing, the ticket is rejected with an "Invalid form data submitted" error.

**Usage**

```php
add_filter('fluent_support/custom_field_required_by_conditions_before_ticket_create', function ($data) {
    if ((int) ($data['default_data']['ticket_product_id'] ?? 0) === 12) {
        $data['required_fields']['custom_data.order_id'] = 'required';
        $data['error_messages']['custom_data.order_id.required'] = __('Order ID is required', 'my-plugin');
    }
    return $data;
}, 10, 1);
```

**Reference**

`$this->app->applyCustomFilters('custom_field_required_by_conditions_before_ticket_create', $data)`

The plugin adds the `fluent_support/` prefix, so hook into `fluent_support/custom_field_required_by_conditions_before_ticket_create`.

This filter is located in <br>
`fluent-support/app/Http/Controllers/CustomerPortalController.php`
</div>
</explain-block>

<explain-block title="fluent_support_previous_ticket_widgets_limit">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve previous ticket widgets limit and modify it.

**Parameters**

- '$limit' (integer) Previous ticket widgets limit

**Usage**

```php
add_filter('fluent_support/previous_ticket_widgets_limit', function ($limit) {
    // ...do something
    return $limit;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/previous_ticket_widgets_limit', 10)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>

</explain-block>

<explain-block title="fst_menu_url_base">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve fluent support admin url base data and modify it.

**Parameters**

- '$urlBase' (string) Fluent support admin url base

**Usage**

```php
add_filter('fst_menu_url_base', function ($urlBase) {
    // ...do something
    return $urlBase;
}, 10, 1);
```

**Reference**

`$urlBase = apply_filters(
    'fst_menu_url_base',
    admin_url('admin.php?page=fluent-support#/')
)`

This filter is located in <br>
`fluent-support/app/Services/Tickets/TicketStats.php`
</div>
</explain-block>

<explain-block title="fst_quick_links">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve list of quick links data and modify it.

**Parameters**

- '$quickLinks' (array) List of quick links

**Usage**

```php
add_filter('fst_quick_links', function ($quickLinks) {
    // ...do something
    return $quickLinks;
}, 10, 1);
```

**Reference**

`apply_filters('fst_quick_links', $quickLinks)`

<b>`$quickLinks` is used here as an illustrative variable to represent the raw array value found in the main filter, demonstrating the quick links data such as active tickets, total tickets, etc.</b>


This filter is located in <br>
`fluent-support/app/Services/Tickets/TicketStats.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_content_before_render">
<hr>
<div class="fs-docs-content">
This filter hook allows you to modify ticket content before WordPress formatting (wpautop, make_clickable, links_add_target) is applied. Use it to sanitize, transform, or enrich raw ticket HTML before it reaches the browser.

**Parameters**

- `$content` (string) The raw ticket content as stored in the database
- `$ticket` (object) The ticket object

**Usage**

```php
add_filter('fluent_support/ticket_content_before_render', function ($content, $ticket) {
    // modify content before formatting
    return $content;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/ticket_content_before_render', $ticket->content, $ticket)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`,<br>
`fluent-support/app/Services/CustomerPortalService.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_content_after_render">
<hr>
<div class="fs-docs-content">
This filter hook allows you to modify ticket content after WordPress formatting (wpautop, make_clickable, links_add_target) has been applied. Use it to further transform or wrap the fully formatted HTML before it is returned to the admin view or Customer Portal.

**Parameters**

- `$content` (string) The formatted ticket content after WordPress processing
- `$ticket` (object) The ticket object

**Usage**

```php
add_filter('fluent_support/ticket_content_after_render', function ($content, $ticket) {
    // modify content after formatting
    return $content;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/ticket_content_after_render', $ticketContent, $ticket)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`,<br>
`fluent-support/app/Services/CustomerPortalService.php`
</div>
</explain-block>

<explain-block title="fluent_support_min_serial_number">
<hr>
<div class="fs-docs-content">
This filter hook allows you to programmatically override the minimum public ticket serial number. The value returned sets the floor for the next serial number Fluent Support assigns — if the highest existing serial number is already above your value, the next number will still increment from there.

**Parameters**

- `$minNumber` (int) The minimum serial number from Global Settings

**Usage**

```php
add_filter('fluent_support/min_serial_number', function ($minNumber) {
    return 5000; // force serial numbers to start at 5000 at minimum
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/min_serial_number', $minNumber)`

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_prefix">
<hr>
<div class="fs-docs-content">
This filter hook allows you to override the public ticket number prefix on a per-ticket or per-product basis. The prefix is prepended to the serial number to form the display ticket number (e.g., `FS-1042`). Return an empty string to suppress the prefix for a specific ticket or product.

**Parameters**

- `$prefix` (string) The global prefix from Global Settings (may be empty)
- `$ticket` (object|null) The ticket object, or null when called outside a ticket context
- `$productId` (int|null) The product ID of the ticket, or null if no product is assigned

**Usage**

```php
add_filter('fluent_support/ticket_prefix', function ($prefix, $ticket, $productId) {
    // assign a different prefix per product
    $prefixes = [
        12 => 'BIL-',
        15 => 'TEC-',
    ];
    return $prefixes[$productId] ?? $prefix;
}, 10, 3);
```

**Reference**

`apply_filters('fluent_support/ticket_prefix', $prefix, $ticket, $productId)`

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`
</div>
</explain-block>

<explain-block title="fluent_support_widgets_by_name">
<hr>
<div class="fs-docs-content">
This filter hook allows you to register a custom widget for the `GET widgets` REST endpoint. `{name}` is the requested widget/filter name (the `filter` request parameter, e.g. `ticket_sidebar`).

**Parameters**

- `$widgets` (array) Widget payload to return — default `[]`
- `$data` (array) Sanitized request data. For `ticket_sidebar`, includes a loaded `ticket` (with its `customer` relation)

**Usage**

```php
add_filter('fluent_support/widgets/ticket_sidebar', function ($widgets, $data) {
    $widgets[] = [
        'title' => 'My Widget',
        'content' => 'Hello ' . $data['ticket']->customer->full_name,
    ];
    return $widgets;
}, 10, 2);
```

**Note:** `{name}` is sanitized to `[a-zA-Z0-9_\-]+` before the filter is built, and any leading `fluent_support_` in the requested name is stripped first.

**Reference**

`apply_filters('fluent_support/widgets/' . $filter, [], $data)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/WidgetsController.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_source_filter_options">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change the ticket sources offered by the advanced filter's Source field (Fluent Support Pro) and the workflow "Ticket Source" condition. Add an entry for a custom source you write to `fs_tickets.source`. The `__none__` key matches tickets with no recorded source (older tickets); it is left out of the workflow condition.

**Parameters**

- '$options' (array) Source slug => label. Defaults: `web`, `email`, `agent_initiated`, `agent_logged` (since 2.5.1), `mcp`, `telegram`, `slack`, `whatsapp`, `fluent_community`, `awesome-support`, `freshdesk`, `helpscout`, `js-helpdesk`, `support-candy`, `zendesk`, `__none__`

**Usage**

```php
add_filter('fluent_support/ticket_source_filter_options', function ($options) {
    $options['my_chat_widget'] = __('Chat widget', 'my-plugin');
    return $options;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/ticket_source_filter_options', $options)`

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_close_activity_source">
<hr>
<div class="fs-docs-content">
This filter hook allows you to mark a ticket close as a system event when an agent's reply closes the ticket. Return `automatic` or `automation` and the activity line reads as a system event instead of something the replying agent did. Fluent Support Pro uses it for inactive-ticket auto-close.

Available since Fluent Support 2.4.7.

**Parameters**

- '$source' (string) Empty for a close by the person replying
- '$ticket' (object) Ticket object

**Usage**

```php
add_filter('fluent_support/ticket_close_activity_source', function ($source, $ticket) {
    if (defined('MY_PLUGIN_CLOSING_TICKETS')) {
        return 'automation';
    }
    return $source;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/ticket_close_activity_source', '', $ticket)`

This filter is located in <br>
`fluent-support/app/Services/Tickets/TicketService.php`
</div>
</explain-block>

<explain-block title="fluent_support_contact_search_partial_allowed">
<hr>
<div class="fs-docs-content">
This filter hook allows you to decide whether the current agent may search contacts by part of a name or email when creating a ticket for a customer. By default only agents with the `fst_sensitive_data` permission can. Other agents find a customer by their full email address only. Support staff and administrators are never offered as contacts.

Available since Fluent Support 2.4.7.

**Parameters**

- '$allowed' (boolean) Whether the agent has the `fst_sensitive_data` permission

**Usage**

```php
add_filter('fluent_support/contact_search_partial_allowed', function ($allowed) {
    return $allowed || current_user_can('manage_options');
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/contact_search_partial_allowed', PermissionManager::currentUserCan('fst_sensitive_data'))`

This filter is located in <br>
`fluent-support/app/Modules/Customers/CustomerController.php`
</div>
</explain-block>

<explain-block title="fluent_support_tickets_list">
<hr>
<div class="fs-docs-content">
This filter hook allows you to modify a page of the admin ticket list before it is returned.

**Parameters**

- '$tickets' (object) Paginated tickets (LengthAwarePaginator)

**Usage**

```php
add_filter('fluent_support/tickets_list', function ($tickets) {
    // ...do something
    return $tickets;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/tickets_list', $tickets)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>
</explain-block>

<explain-block title="fluent_support_ticket_view_data">
<hr>
<div class="fs-docs-content">
This filter hook allows you to modify the data returned for the single ticket screen in the admin.

**Parameters**

- '$data' (array) Ticket view response: `ticket`, `responses`, `agent_id` and, when present, `watchers` and `fluentcrm_profile`
- '$ticket' (object) The viewed ticket
- '$scheduledRows' (object) Unsent scheduled replies (Collection), kept out of `responses`

**Usage**

```php
add_filter('fluent_support/ticket_view_data', function ($data, $ticket, $scheduledRows) {
    // ...do something
    return $data;
}, 10, 3);
```

**Reference**

`apply_filters('fluent_support/ticket_view_data', $data, $ticket, $scheduledRows)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_field_labels">
<hr>
<div class="fs-docs-content">
This filter hook supplies the ticket custom field definitions used by `Ticket::customData()`. Fluent Support Pro answers it; without Pro it returns an empty array and tickets have no custom data.

**Parameters**

- '$fields' (array) Custom field definitions keyed by field slug
- '$scope' (string) `admin` or `public` (customer portal)

**Usage**

```php
add_filter('fluent_support/custom_field_labels', function ($fields, $scope) {
    // ...do something
    return $fields;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/custom_field_labels', [], $scope)`

Since 2.5.2 the Customer Portal also uses the `public` fields to decide which submitted values it accepts.

This filter is located in <br>
`fluent-support/app/Models/Ticket.php`,<br>
`fluent-support/app/Modules/CustomerPortal/PortalController.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_fields_rendered">
<hr>
<div class="fs-docs-content">
This filter hook supplies the rendered custom fields shown in the admin ticket sidebar. Fluent Support Pro answers it.

Since 2.5.3, Pro also runs it to check the choices an agent sends for integration fields, so a choice missing here is not saved.

**Parameters**

- '$renderedFields' (array) Rendered custom fields
- '$customer' (object) The ticket's customer
- '$scope' (string) Always `admin` here

**Usage**

```php
add_filter('fluent_support/custom_fields_rendered', function ($renderedFields, $customer, $scope) {
    // ...do something
    return $renderedFields;
}, 10, 3);
```

**Reference**

`apply_filters('fluent_support/custom_fields_rendered', [], $ticket->customer, 'admin')`

This filter is located in <br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>
</explain-block>

<explain-block title="fluent_support_schedule_response">
<hr>
<div class="fs-docs-content">
This filter hook schedules an agent reply instead of sending it, when the reply request contains `scheduled_at`. Fluent Support Pro answers it; if nothing returns response data, the request fails with "Scheduling replies needs Fluent Support Pro."

**Parameters**

- '$responseData' (array|null) `null` until a handler schedules the reply; return the response data
- '$data' (array) The reply payload
- '$agent' (object) The replying agent
- '$ticket' (object) Ticket data
- '$scheduledAt' (int) Unix timestamp to send at

**Usage**

```php
add_filter('fluent_support/schedule_response', function ($responseData, $data, $agent, $ticket, $scheduledAt) {
    // ...do something
    return $responseData;
}, 10, 5);
```

**Reference**

`apply_filters('fluent_support/schedule_response', null, $data, $agent, $ticket, $scheduledAt)`

This filter is located in <br>
`fluent-support/app/Http/Controllers/ResponseController.php`
</div>
</explain-block>

<explain-block title="fluent_support_portal_ticket_custom_data">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change or drop the custom field values a customer submits, before the ticket is created (since 2.5.1). It runs for tickets from the Customer Portal and from a Fluent Forms feed. Fluent Support Pro uses it to drop values the form did not offer this customer, such as another buyer's order.

**Parameters**

- '$customData' (array) Submitted values keyed by custom field slug
- '$customer' (object) The customer the ticket is created for

**Usage**

```php
add_filter('fluent_support/portal_ticket_custom_data', function ($customData, $customer) {
    // my_customer_owns_license() is your own check
    if (!empty($customData['license_key']) && !my_customer_owns_license($customer->email, $customData['license_key'])) {
        unset($customData['license_key']);
    }
    return $customData;
}, 10, 2);
```

**Reference**

`apply_filters('fluent_support/portal_ticket_custom_data', $customData, $customer)`

This filter is located in <br>
`fluent-support/app/Modules/CustomerPortal/PortalController.php`,<br>
`fluent-support/app/Services/Integrations/FluentForm/FeedIntegration.php`
</div>
</explain-block>
