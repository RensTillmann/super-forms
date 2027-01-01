---
description: >-
  Login to your WordPress site. Navigate to Dashboard > Updates. Then click
  "Check again". Now select the plugins that require updating and click "Update
  Plugins".
---

# How to update the plugin

{% hint style="info" %}
**Updating does not clean an earlier compromise.** If your site previously ran vulnerable software, including a plugin that has since been removed, consider a security review as well as updating. Follow [Scan your WordPress site with Wordfence](wordpress-security-scan-wordfence.md) to run a scan, review findings safely, and understand when to ask for expert help.
{% endhint %}

## Automatic updates

Super Forms can be **updated automatically** via your WordPress dashboard without the need to delete the plugin and re-upload it. Whenever a new update is available WordPress will automatically show you a message in your dashboard that you can update the plugin. You can simply click on `Update now` to start the update process.

You can also **manually check** for new updates if required. In order to do this you can go to `Dashboard` > `Updates`. Here you can click on `Check again`. WordPress will now check every plugins repository for new versions. If a newer version was found it will display the new version and you will be able to **update the plugin**.

## Manual updates

Use this when the update doesn't show in WordPress. You don't have to delete the plugin first: your forms, entries and settings stay.

1. Back up your site.
2. Look up your version of Super Forms under **Plugins > Installed Plugins**, and download the file for it from the table below.
3. In WordPress, go to **Plugins > Add New Plugin > Upload Plugin**.
4. Choose the file you downloaded and click **Install Now**.
5. Click **Replace current with uploaded**.

| Your version | Download | Requires |
| --- | --- | --- |
| 6.4, or 6.3.600 and higher (beta) | [Super Forms 6.4.011 (beta)](https://super-forms.com/download-super-forms-beta.php) | PHP 7.4 or higher |
| All other versions | [Super Forms 6.3.324](https://super-forms.com/download-super-forms-stable.php) | PHP 7.1 or higher |

{% hint style="warning" %}
Don't install 6.3.324 on a site that runs the beta, or the beta on a site that doesn't.
{% endhint %}

{% hint style="info" %}
**No "Replace current with uploaded" button?** Your WordPress is older than version 5.5. Update WordPress first.
{% endhint %}

## Is it a security update?

Updating doesn't remove malware that may already be on your site. So after the update:

1. Open **Users** in WordPress and check for administrators you don't know. If you find one, contact your hosting provider right away.
2. [Scan your site with Wordfence](wordpress-security-scan-wordfence.md).

Don't use Super Forms anymore? Then delete it under **Plugins > Installed Plugins**, and still do these two checks.
