### Use gnupg

But *which gnupg* ?

1. use any available GnuPG-compatible app using DECRYPT Intent

    * TODO find and commit experiment with APG, adjust experiment to work with all below

1. use [guardianproject gnupg](https://github.com/guardianproject/gnupg-for-android)?

    * under heavy development
    * is exactly what we need on mobile
    * Q: can the GNUPGHOME/app_home directory be linked to our secure vault?
    * [adventures](https://guardianproject.info/2012/03/15/adventures-in-porting-gnupg-2-1-x-to-android/)

1. include own version of gnupg?

    * probably lots of work
    * guardianproject did that already

1. use ICryptoService from [OpenPGP Keychain](https://github.com/openpgp-keychain/openpgp-keychain/)? (allowing the user to choose)

    * follow-up of APG
    * modern UI
    * Java implementation
    * supposedly guardianproject will also support ICryptoService API (TODO REFERENCE)
    * [Discussion about inclusion in K-9 Mail](https://groups.google.com/forum/?fromgroups=.!topic/k-9-dev/0KwkFfuIY_Q)


Possible solution: Use Intent for now, maybe Guardian Project GnuPG in future, or even _also_ support ICryptoService one day?
