---
description: >-
  Change how cookies are stored by altering the `secure` and `httponly`
  parameters.
---

# Altering cookie secure and httponly parameters

Most websites don't need this code. On a website with https, Super Forms already stores a secure cookie, and JavaScript can't read it (`HttpOnly`).

### Force a secure cookie

Use this only when the website runs on https behind a proxy or load balancer, and WordPress doesn't notice that it is https (`is_ssl()` returns false).

{% hint style="warning" %}
Don't use this on a website without https. The browser then doesn't send the cookie back, and features such as saving form progress stop working.
{% endhint %}

```php
function f4d_super_cookie_secure_filter($secure) {
    return true;
}
add_filter( 'super_cookie_secure_filter', 'f4d_super_cookie_secure_filter' );
```

### HttpOnly

There is also a filter `super_cookie_httponly_filter`. Leave it alone: with `HttpOnly` switched off, a harmful script on the page can read the cookie.
