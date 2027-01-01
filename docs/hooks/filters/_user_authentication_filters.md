<explain-block title="fluent_support_login_form_args"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve login arguments and change them.

**Parameters**

- '$loginArgs' (array) Login arguments data

**Usage**

```php
add_filter('fluent_support/login_form_args', function ($loginArgs) {
    // ...do something
    return $loginArgs;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/login_form_args', [
            'echo'           => false,
            'redirect'       => $redirect,
            'remember'       => true,
            'value_remember' => true,
        ])
`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`
</div>
</explain-block>

<explain-block title="fluent_support_custom_registration_form_fields_key">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve custom registration form field keys and modify them. In `Helper::getCustomRegistrationFieldKeys()` the default is the keys enabled in the business settings (`custom_registration_form_field`) that are also known registration field options; a non-array return is treated as an empty list. The other two call sites start from an empty array.

**Parameters**

- '$registrationFieldKeys' (array) List of custom registration form field keys

**Usage**

```php
add_filter('fluent_support/custom_registration_form_fields_key', function ($registrationFieldKeys) {
    // ...do something
    return $registrationFieldKeys;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/custom_registration_form_fields_key', array_values($keys))`,<br>
`apply_filters('fluent_support/custom_registration_form_fields_key', [])`

This filter is located in <br>
`fluent-support/app/Services/Helper.php`,<br>
`fluent-support/app/Models/Traits/CustomerTrait.php`,<br>
`fluent-support/app/Http/Controllers/TicketController.php`
</div>
</explain-block>

<explain-block title="fluent_support_before_registration_form_close"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve registration form data and modify them.

**Parameters**

- '$content' (string) Form content
- '$registrationFields' (array) Form fields data
- '$attributes' (array) Data associate with the registration form

**Usage**

```php
add_filter('fluent_support/before_registration_form_close', function ($content, $registrationFields, $attributes) {
    // ...do something
    return $content;
}, 10, 3);
```

**Reference**
`apply_filters('fluent_support/before_registration_form_close', '', $registrationFields, $attributes)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`

</div>
</explain-block>

<explain-block title="fluent_support_registration_form_fields"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve default registration from fields add the and modify them.

**Parameters**

- '$fields' (array) Default registration Form fields

**Usage**

```php
add_filter('fluent_support/registration_form_fields', function ($fields) {
    // ...do something
    return $fields;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/registration_form_fields', $fields)`

<b>`$fields` is used here as an illustrative variable to represent the raw array value found in the main filter, demonstrating the registration form fields data.</b>

This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`

</div>
</explain-block>

<explain-block title="fluent_support_custom_registration_form_fields"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve custom registration from fields add the and modify them.

**Parameters**

- '$customFields' (array) Custom registration Form fields

**Usage**

```php
add_filter('fluent_support/custom_registration_form_fields', function ($customFields) {
    // ...do something
    return $customFields;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/custom_registration_form_fields', $customFields)`

<b>`$customFields` is used here as an illustrative variable to represent the raw array value found in the main filter, demonstrating the custom registration form fields data.</b>


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`,<br>
`fluent-support/app/Modules/Customers/CustomerController.php`

</div>
</explain-block>

<explain-block title="fluent_support_reset_password_form"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve Reset password form filed and modify them.

**Parameters**

- '$field' (array) Reset password form filed


**Usage**

```php
add_filter('fluent_support/reset_password_form', function ($field) {
    // ...do something
    return $field;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/reset_password_form', [
            'user_login' => [
                'required'    => true,
                'type'        => 'text',
                'label'       => __('Email Address', 'fluent-support'),
                'id'          => 'fst_email',
                'placeholder' => __('Your Email Address', 'fluent-support')
            ]
        ])`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_loading_icon"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve icon data and modify them.

**Parameters**

- '$loadingIcon' (string) Icon data


**Usage**

```php
add_filter('fluent_support/signup_loading_icon', function ($loadingIcon) {
    // ...do something
    return $loadingIcon;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_loading_icon', $loadingIcon)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`


</div>
</explain-block>

<explain-block title="fluent_support_auth_shortcode_defaults"> 
<summary class="fs-docs-title">fluent_support_auth_shortcode_defaults</summary>
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve shortcode behavior for agent and modify them.

**Parameters**

- '$shortCodeDefaults' (array) shortcode behavior for agent


**Usage**

```php
add_filter('fluent_support/auth_shortcode_defaults', function ($shortCodeDefaults) {
    // ...do something
    return $shortCodeDefaults;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/auth_shortcode_defaults', [
            'auto-redirect'       => false,
            'redirect-to'         => Helper::getPortalBaseUrl(),
            'hide'                => false,
            'show-signup'         => false,
            'show-reset-password' => false,
        ])`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthForms.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_form_data"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve signup form data and modify them.

**Parameters**

- '$formData' (array) Signup form data


**Usage**

```php
add_filter('fluent_support/signup_form_data', function ($formData) {
    // ...do something
    return $formData;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_form_data', $request->all())`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_create_user_error"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve create user error message and modify it.

**Parameters**

- '$errorMessage' (array) Create user error message


**Usage**

```php
add_filter('fluent_support/signup_create_user_error', function ($errorMessage) {
    // ...do something
    return $errorMessage;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_create_user_error',['error' => $userId->get_error_message()])`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_complete_response"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve and modify registration success message and redirect URL data.

**Parameters**

- '$data' (array) Success message and redirect url data: `message` (string) and `redirect` (string)

The returned `redirect` is passed through `wp_validate_redirect()`, so a URL on another host falls back to the portal URL.

**Usage**

```php
add_filter('fluent_support/signup_complete_response', function ($data) {
    // ...do something
    return $data;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_complete_response', [
    'message' => __('Successfully registered to the site.', 'fluent-support'),
    'redirect' => Arr::get($formData, '__redirect_to', Helper::getPortalBaseUrl())
])`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_validation_rules"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve and modify signup validation rules data.

**Since 2.5.2:** a length limit for `first_name` and `last_name` is added after this filter, so it stays even if you replace those rules. Change it with [`fluent_support/signup_first_name_max_length`](#fluent_support_signup_first_name_max_length).

**Parameters**

- '$rules' (array) signup validation rules data

**Usage**

```php
add_filter('fluent_support/signup_validation_rules', function ($rules) {
    // ...do something
    return $rules;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_validation_rules', $rules)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_reset_password_mail_subject"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve reset password mail subject and modify it.

**Parameters**

- '$subject' (string) reset password mail subject data

**Usage**

```php
add_filter('fluent_support/reset_password_mail_subject', function ($subject) {
    // ...do something
    return $subject;
}, 10, 1);
```

**Reference**
`apply_filters("fluent_support/reset_password_mail_subject", sprintf(__('Reset your password for %s support portal', 'fluent-support'), get_bloginfo('name')))`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>

</explain-block>

<explain-block title="fluent_support_reset_password_message">
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve reset password email body text and modify it.

**Parameters**

- '$message' (string) Reset password email body text
- '$user_data' (object) User data
- '$resetLink' (string) Reset link data
**Usage**

```php
add_filter('fluent_support/reset_password_message', function ($message, $user_data, $resetLink) {
    // ...do something
    return $message;
}, 10, 3);
```

**Reference**
`apply_filters('fluent_support/reset_password_message', $message, $user_data, $resetLink)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_validation_messages"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve user signup validation message and modify it.

**Parameters**

- '$arg' (array) An array containing the arguments data for signup validation
- '$rules' (array) An array representing the rules for signup validation

**Usage**

```php
add_filter('fluent_support/signup_validation_messages', function ($arg, $rules) {
    // ...do something
    return $rules;
}, 10, 2);
```

**Reference**
`apply_filters('fluent_support/signup_validation_messages', [], $rules)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_email"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve email address used for signup and modify it.

**Parameters**

- '$email' (string) Email address used for signup

**Usage**

```php
add_filter('fluent_support/signup_email', function ($email) {
    // ...do something
    return $email;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_email', Arr::get($formData, 'email'))`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`


</div>
</explain-block>

<explain-block title="fluent_support_signup_username"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve user name used for signup and modify it.

**Parameters**

- '$userName' (string) user name used for signup

**Usage**

```php
add_filter('fluent_support/signup_username', function ($userName) {
    // ...do something
    return $userName;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_username', Arr::get($formData, 'username'))`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`

</div>
</explain-block>

<explain-block title="fluent_support_signup_password"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve password used for signup and modify it.

**Parameters**

- '$password' (string) Password used for signup

**Usage**

```php
add_filter('fluent_support/signup_password', function ($password) {
    // ...do something
    return $password;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/signup_password', $password)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`

</div>
</explain-block>

<explain-block title="fluent_support_update_user_data"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve user data and modify it.

**Parameters**

- '$data' (array) User data

**Usage**

```php
add_filter('fluent_support/update_user_data', function ($data) {
    // ...do something
    return $data;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/update_user_data', $data)`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`

</div>

</explain-block>

<explain-block title="fluent_support_user_role"> 
<hr>
<div class="fs-docs-content">
This filter hook allows you to retrieve user role and modify it.

**Parameters**

- '$setRole' (string) User role

**Usage**

```php
add_filter('fluent_support/user_role', function ($setRole) {
    // ...do something
    return $setRole;
}, 10, 1);
```

**Reference**
`apply_filters('fluent_support/user_role', 'subscriber')`


This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`,<br>
`fluent-support/app/Modules/Auth/FluentAuthBridge.php`

</div>
</explain-block>

<explain-block title="fluent_support_reset_password_link">
<hr>
<div class="fs-docs-content">
This filter hook allows you to override the link text used for the password reset button in the reset password email.

**Parameters**

- `$linkText` (string) The default link text, e.g. "Reset your password for {Site Name}"

**Usage**

```php
add_filter('fluent_support/reset_password_link', function ($linkText) {
    return 'Click here to reset your password';
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/reset_password_link', sprintf(__('Reset your password for %s', 'fluent-support'), get_bloginfo('name')))`

This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`
</div>
</explain-block>

<explain-block title="fluent_support_signup_verification_hourly_limit">
<hr>
<div class="fs-docs-content">
This filter hook allows you to override how many signup verification codes may be requested per hour before requests are rate-limited.

**Parameters**

- `$globalLimit` (integer) Maximum verification requests per hour — default `100`

**Usage**

```php
add_filter('fluent_support/signup_verification_hourly_limit', function ($globalLimit) {
    return 50;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/signup_verification_hourly_limit', 100)`

This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`
</div>
</explain-block>

<explain-block title="fluent_support_signup_verification_mail_subject">
<hr>
<div class="fs-docs-content">
This filter hook allows you to override the subject line of the signup verification code email.

**Parameters**

- `$mailSubject` (string) The default subject, e.g. "Your registration verification code for {Site Name}"

**Usage**

```php
add_filter('fluent_support/signup_verification_mail_subject', function ($mailSubject) {
    return 'Your verification code';
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/signup_verification_mail_subject', sprintf(__('Your registration verification code for %s', 'fluent-support'), get_bloginfo('name')))`

This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthService.php`
</div>
</explain-block>

<explain-block title="fluent_support_use_fluent_auth_forms">
<hr>
<div class="fs-docs-content">
This filter hook decides whether the customer portal login and signup forms are rendered by FluentAuth when FluentAuth is installed, even if FluentAuth's own forms setting is off. It runs on `init` priority 1, so add it from a plugin or the theme's `functions.php`. By default the portal adopts FluentAuth's forms unless Fluent Support's own portal 2FA (`enable_two_fa`) is on, because switching would turn that 2FA off and FluentAuth's 2FA may not cover customer roles.

**Parameters**

- '$adopt' (boolean) Whether to use FluentAuth's forms. Default `true`, or `false` while Fluent Support's 2FA is enabled

**Usage**

```php
// Keep Fluent Support's own portal forms even when FluentAuth is active
add_filter('fluent_support/use_fluent_auth_forms', '__return_false');
```

**Reference**

`apply_filters('fluent_support/use_fluent_auth_forms', $adopt)`

This filter is located in <br>
`fluent-support/app/Modules/Auth/FluentAuthBridge.php`
</div>
</explain-block>

<explain-block title="fluent_support_require_email_verification">
<hr>
<div class="fs-docs-content">
This filter hook allows you to turn off the email check that a WordPress account must pass before the Customer Portal opens (since 2.5.2). By default a new account, or one whose email changed without proof, sees a "verify your email" screen until it proves it owns the inbox. Support agents are not affected.

Returning `false` restores the behavior before 2.5.2: no verify screen, and a new account takes over the unlinked customer records on its email at registration.

**Warning:** on a site where a registration form logs users in without checking their email (WooCommerce account creation and many signup forms), `false` lets anyone who registers with a customer's email read that customer's tickets. If only your own form checks the inbox, use [`fluent_support/registration_email_verified`](#fluent_support_registration_email_verified) instead.

**Parameters**

- '$required' (boolean) Whether accounts must verify their email. Default `true`

**Usage**

```php
add_filter('fluent_support/require_email_verification', '__return_false');
```

**Reference**

`apply_filters('fluent_support/require_email_verification', true)`

This filter is located in <br>
`fluent-support/app/Services/EmailClaimService.php`
</div>
</explain-block>

<explain-block title="fluent_support_registration_email_verified">
<hr>
<div class="fs-docs-content">
This filter hook allows you to tell Fluent Support whether the registration that is running proved that the new user owns their email address (since 2.5.2). When `true`, the account takes over the unlinked customer records on that address at once. When `false`, the Customer Portal stays closed until the user verifies the email.

Return `true` only when your registration form checked the inbox, for example with an emailed code or link. A form that logs the user in right after registration without such a check must return `false`.

It does not run when [`fluent_support/require_email_verification`](#fluent_support_require_email_verification) returns `false`.

**Parameters**

- '$proven' (boolean) `true` when Fluent Support recognized the registration as proven, i.e. '$source' is not empty
- '$user' (object) The `WP_User` that was just registered
- '$source' (string) What proved it: `portal_signup` (Customer Portal signup code), `fluent_auth` (FluentAuth signup code), `user_manager` (created by a logged-in user who can create users), `cli` (WP-CLI) or an empty string

**Usage**

```php
add_filter('fluent_support/registration_email_verified', function ($proven, $user, $source) {
    // my_form_verified_email() is your own check that an emailed code was entered
    if (!$proven && my_form_verified_email($user->user_email)) {
        return true;
    }
    return $proven;
}, 10, 3);
```

**Reference**

`apply_filters('fluent_support/registration_email_verified', (bool) $source, $user, $source)`

This filter is located in <br>
`fluent-support/app/Services/EmailClaimService.php`
</div>
</explain-block>

<explain-block title="fluent_support_signup_first_name_max_length">
<hr>
<div class="fs-docs-content">
This filter hook allows you to change how many characters a visitor may use for their name on the Customer Portal signup form (since 2.5.2). Despite its name, the limit applies to both the first and the last name.

**Parameters**

- '$maxLength' (integer) Characters allowed. Default `60`

**Usage**

```php
add_filter('fluent_support/signup_first_name_max_length', function ($maxLength) {
    return 100;
}, 10, 1);
```

**Reference**

`apply_filters('fluent_support/signup_first_name_max_length', 60)`

This filter is located in <br>
`fluent-support/app/Modules/Auth/AuthController.php`
</div>
</explain-block>
