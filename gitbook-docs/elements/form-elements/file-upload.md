---
description: >-
  How to add a file upload field (element) to your WordPress form so that users
  can upload single or multiple images and documents at once.
---

# File upload



{% hint style="danger" %}
**Important:** make sure to read the [Secure file uploads](../../quick-start/secure-file-uploads.md) sections to understand how and where files are uploaded and handled based on your settings.
{% endhint %}

### About

The File upload element allows users to select an image or document from their device (mobile or desktop) for upload. This can be useful to gather additional information based on the use case of your WordPress form. For instance, if you own a car repair company and you want a customer to upload detailed photo's of the damage, they could do so via the File upload element. An example of how this would look on the front-end can be seen below:

<div align="left"><figure><img src="../../.gitbook/assets/image (85).png" alt="Example of a File upload element on your WordPress form."><figcaption><p>Example of a File upload element on your WordPress form.</p></figcaption></figure></div>

### Adding the File upload element to your form

Simply drag and drop the `File upload` element to your canvas:

<div align="left"><figure><img src="../../.gitbook/assets/image (34).png" alt="Adding the file upload element to your form."><figcaption><p>Adding the file upload element to your form.</p></figcaption></figure></div>

### Making the file upload required

To make the file upload required (at least 1 or more files are required) you can change the `Min characters/selections allowed` setting under the **Advanced** section when editing the File upload element as shown below. In the below example the user must upload at least 1 file.

<div align="left"><figure><img src="../../.gitbook/assets/image (36).png" alt="Require a minimum amount of file uploads."><figcaption><p>Require a minimum amount of file uploads.</p></figcaption></figure></div>

### Setting a maximum file limit

If you want to limit the amount of files a user can upload you can change the `Max characters/selections allowed` setting under the **Advanced** section when editing the File upload element as shown below. In the below example the user is allowed to upload a maximum of 5 files in total.

<div align="left"><figure><img src="../../.gitbook/assets/image (77).png" alt="Allow a maximum amount of file uploads."><figcaption><p>Allow a maximum amount of file uploads.</p></figcaption></figure></div>

### Allow only specific extensions

If you want the user to only be able to upload specific file extension(s) then you can configure them via the below setting.

<div align="left"><figure><img src="../../.gitbook/assets/image (73).png" alt="Define file extensions for your WordPress form file upload element"><figcaption><p>Allowing only specific file extensions for file upload for your WordPress site.</p></figcaption></figure></div>

### Limit the file size

<div align="left"><figure><img src="../../.gitbook/assets/image (27).png" alt="Define maximum file upload size"><figcaption><p>Setting a maximum file upload size.</p></figcaption></figure></div>

### Delete the files after sending the form

To send uploaded files by email without keeping them on the server, go to **Super Forms > Settings > File Upload Settings** and enable **Delete files from server after the form was submitted**.
