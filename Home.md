## pass-android

Android password manager app compatible with [pass](http://www.zx2c4.com/projects/password-store/), the standard unix password manager.

## Core Features

1. [Secure Copy & Paste](Secure Copy & Paste) - [#2](//github.com/ssimroth/pass-android/issues/2)

    Control the Clipboard (i.e. clear after 45 seconds). Don't let unauthorized apps access the password you want to copy & paste.

1. [Browse passwords](Browse passwords) to copy or show

    Recursively browse the directories with passwords. Allow to copy or show.

1. Use [GnuPG](gnupg) - [#4](//github.com/ssimroth/pass-android/issues/4)

    Full compatibility with pass and the gnupg toolchain.

1. [Import & Update passwords](Import & Update passwords) - [#5](//github.com/ssimroth/pass-android/issues/5)

    One-way push of passwords from computer to device.

1. [Secure Passphrase & Password Cache](Secure Passphrase & Password Cache)

    Don't leak anything. But don't make the mobile life too uncomfortable.

1. [Configuration](Configuration)

    Preferences. Let the user decide. As much as possible.

1. Modern UI and [App Architecture](App Architecture)

    Pleasant to the eye. Easily extensible. Hackable.

## Secondary Features

1. [Secure Password Storage](Secure Password Storage) - [#1](//github.com/ssimroth/pass-android/issues/1)

    Encrypted container for passwords to hide even their file names.

1. [Built-in keyboard](Built-in keyboard) for passphrase entry - [#3](//github.com/ssimroth/pass-android/issues/3)

    Don't let other apps snoop the passphrase. Be paranoid.

## Feature Wishlist

Maybe one day support:

1. Searching for a password
1. Sharing of a password (TODO: analyse security impact)
1. Creation of passwords
1. Real 2-way sync (with conflict handling / merging)
1. Security tips, like "Did you know..." you can improve your ~/.gnupg/gpg.conf settings? i.e. improve hashing algorithms used, see bettercrypto.org
1. Improve security by including PRNG fixes.  [Some SecureRandom Thoughts](http://android-developers.blogspot.de/2013/08/some-securerandom-thoughts.html).
