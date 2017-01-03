NetHack is now available in the Windows Store.

Need help playing NetHack?  Please checkout the [Guidebook](https://github.com/barthouse/NetHackPublic/blob/Nethack-3.6.0.uwp/doc/Guidebook.txt) for general information on playing NetHack.

Information specific to the Windows Store NetHack application can be found right here.

Generally, following the Guidebook is all you need to play the Windows Store version of NetHack.

There are some things to be aware of:
* only "tty" windows are supported currently
* mouse is supported by default and you can turn on the clicklook option
* setting options by environment variables is not supported.
* finding the defaults.nh file (used to set options) can be difficult.  It can be found in the local cache for your store application.  Assuming your apps are stored on your 'C' drive and your username is 'yourusernam', it can be found at:
    c:\users\yourusername\AppData\Local\Packages\56403BartletSoftware.Nethack_9axwkv1njepk4\LocalStateAppData\Local\Packages\56403BartletSoftware.Nethack_9axwkv1njepk4\LocalState\defaults.nh
* we will make setting persistent options easier in the next release (couple of weeks)