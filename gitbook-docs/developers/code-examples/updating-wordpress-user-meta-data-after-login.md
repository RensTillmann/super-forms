---
description: >-
  If you require to update some user meta data after the user logged in to your
  WordPress site you can use one of the below codes.
---

# Updating WordPress user meta data after login

{% hint style="warning" %}
**Needs Super Forms 6.4 (beta).** Method 1 uses `super_before_login_user_action`, which the stable 6.3 version doesn't have. On 6.3, use Method 2.
{% endhint %}

### Method 1 (recommended)

{% hint style="warning" %}
This method needs Super Forms **6.4 (beta)**. On the stable 6.3 version, use Method 2.
{% endhint %}

The preferred method would be to use the build in Super Forms hook, using the code below. Simply replace `push_id` with your form field name and `custom_user_meta_data_key` with the user meta data key that you would like to update.

```php
add_action('super_before_login_user_action', '_super_update_user_meta_data_after_login', 1);
function _super_update_user_meta_data_after_login($x){
    extract(shortcode_atts(array('data'=>array(), 'user_id'=>0), $x));
    // We want to update some user meta data from a hidden field named `push_id`
    $fieldName = 'push_id';
    $metaKey = 'custom_user_meta_data_key';
    // In case the field is empty, we don't do anything since the user might have logged in via other means
    if(empty($data[$fieldName])) return;
    $data = wp_unslash($data);
    $metaValue = trim(sanitize_text_field($data[$fieldName]['value']));
    // Now update user meta
    update_user_meta($user_id, $metaKey, $metaValue);
}
```

### Method 2

{% hint style="info" %}
This method works in both 6.3 and 6.4.
{% endhint %}

This method uses the WordPress action `wp_login`. It only runs when someone logs in with a Super Forms login form, so not when the visitor was already logged in. Replace `my_form_field_name` with the field name and `my_custom_user_meta_key` with the user meta key to update.

```php
add_action('wp_login', '_super_update_user_meta_on_login', 10, 2);
function _super_update_user_meta_on_login($user_login, $user){
    // Only for a login with a Super Forms form
    if(!isset($_POST['action']) || $_POST['action']!=='super_submit_form') return;
    if(empty($_POST['data']) || !is_string($_POST['data'])) return;
    $data = json_decode(wp_unslash($_POST['data']), true);
    if(!is_array($data) || empty($data['my_form_field_name']['value'])) return;
    if(!is_string($data['my_form_field_name']['value'])) return;
    $metaValue = trim(sanitize_text_field($data['my_form_field_name']['value']));
    update_user_meta($user->ID, 'my_custom_user_meta_key', $metaValue);
}
```
