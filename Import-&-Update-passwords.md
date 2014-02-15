Push passwords 1-way to the device

via:

1. internal webserver? i.e. [nanohttpd](https://github.com/guardianproject/nanohttpd)
1. Git?
1. custom Android SyncAdapter ... but fetch from where?
1. ...?

preferably use a commandline tool to update the passwords on the device. we are already using the commandline with pass!

Idea: use webserver that needs to be started explicitly in local Wifi home network, showing the IP and random port number. Then connect with `pass-push 192.168.1.123:46738` tool to this address and send password gpg files to this address as HTTP POST with full directory name.

TODO: How to handle deletes and moves? Consider every password that didn't receive a push (HTTP POST / HEAD?) as "to delete"?