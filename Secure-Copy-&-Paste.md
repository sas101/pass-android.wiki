* [Android Copy & Paste Guide](http://developer.android.com/guide/topics/text/copy-paste.html)
* watch out for [ClipboardManager.OnPrimaryClipChangedListener](http://developer.android.com/reference/android/content/ClipboardManager.OnPrimaryClipChangedListener.html)!
* probably safer solution: use [ContentProvider](http://developer.android.com/guide/topics/text/copy-paste.html#Provider)
* and control access via [Binder.getCallingUid()](http://developer.android.com/reference/android/os/Binder.html#getCallingUid%28%29)
* then ask the user, if he really wants to paste the current password into this application
* see also [this discussion](https://groups.google.com/forum/.!topic/android-security-discuss/gl9pxKjH6yE)

#### TODO: Write Demo/Test Apps for Secure Copy & Paste via ContentProvider
* Copy App with ContentProvider and Access Control
* Paste App can be anything, but should be a simple app that explores the Clipboard