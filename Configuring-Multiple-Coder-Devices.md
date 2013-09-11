_A new Coder device will announce itself at the http://coder.local/ URL, with wireless configuration available on the CoderConfig network. With multiple devices, as you'll want each Coder device to have its own URL and config network. Setting up a network with more than one Coder device, as you may wish to do in a lab or classroom, is possible with just a bit of planning and up-front configuration._

## 1. Give each device a unique hostname
Instead of _coder.local_, each device will need a unique host name. In a lab, you might want this to be _coder01.local_, _coder02.local_, _coder03.local_, and so on.

The hostname for a Coder device is read at boot time from **coder_settings/hostname.txt** on the SD Card boot partition. This file can be edited from a laptop or PC using a standard text editor. By default, it contains the word _coder_. Change this to _coder01_ for the first device, _coder02_ for the second device, and so on to give each device a unique host name.

Once you've saved your changes, boot Coder with the updated SD Card. It will announce its mDNS url at _http://[hostname].local_.

## 2. Give each device an identifiable Coder name
In Coder's settings, the default Coder name is _Coder_. This name will appear on the sign in screen and is helpful for identifying the Coder device you are connected to. With multiple devices, you will probably want to change this to reflect the hostname.

Log in to each device, click the gear icon, and then set the Coder name for each device. Ie. _Coder01_, _Coder02_, _Coder03_, and so on. With this change, when you connect to http://coder01.local/, you'll see "Coder01" at the top of your screen.

## 3. Give each device a unique wireless config network _(optional)_
If you are configuring your devices with a wireless connection, you'll want to make sure they each have a unique config network. By default, they will all try to make a _CoderConfig_ network during setup, and they will conflict with each other.

To give each device a unique config network, you can prepare your SD Card with a special file that will preset its wireless settings.