# Frida Android Mod Menu

## What is this?

This is a Java mod menu specially made for Frida. It is based on [Android-Mod-Menu](https://github.com/LGLTeam/Android-Mod-Menu) by [LGLTeam](https://github.com/LGLTeam).

## How it works?

By loading a custom dex file into the target process, we can call the methods inside it from Frida. This is done by using the `Java.openClassFile` method from Frida [JavaScript API](https://frida.re/docs/javascript-api/#java).

See the example [project](https://github.com/maarsalien/frida-android-mod-menu-example) for more info.

## Q&A

**I know programming, but I don't know Frida. Can I use this?** \
Of course, but you must comprehend what [Frida](https://frida.re) is and what it does first.


**I dont have a pc, can I use this?** \
Yes, you can use [Termux](https://termux.com) to run Frida on your Android device. Follow [this](https://github.com/apkpenetrator-re/Frida-Server-Setup-in-Termux) guide to setup Frida server on Termux.

**I don't have a rooted device, can I use this?** \
Yes, you can use this on a non-rooted device. see [How to use Frida without root](https://lief-project.github.io/doc/latest/tutorials/09_frida_lief.html) for more info.


**Does this work on iOS?** \
No, it doesn't. It is only for Android.

**Does this work on emulators?** \
Not tested, but it should work.

**I don't know programming, but I want to hack my (not so) favorite game. Can I use this?** \
You'll have a hard time, sorry!


