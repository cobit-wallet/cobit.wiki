The Cobit Developers cross-sign deterministic builds to help verify the integrity of the download files.
See the [security auditing page](https://github.com/cobit-wallet/cobit/wiki/Security-Auditing) for more information on obtaining the signatures.

## Android

[Download from the Google Play Store.](https://play.google.com/store/apps/details?id=com.cobit)

Alternatively, you can download [android-release-unsigned.apk](https://github.com/cobit-wallet/cobit/releases/download/v0.1.0-alpha/android-release-unsigned.apk) and install it manually.

## Linux

Download [Cobit-linux.zip](https://github.com/cobit-wallet/cobit/releases/download/v0.1.0-alpha/Cobit-linux.zip), extract it and double-click `Cobit Bitcoin Wallet`.

Note: the initial start-up time might be slow. Be patient.

## Windows

Download [Cobit-win64.zip](https://github.com/cobit-wallet/cobit/releases/download/v0.1.0-alpha/Cobit-win64.zip), extract it and double-click `Cobit.exe`.

Note: the initial start-up time might be slow. Be patient.

## Chrome app

As of Nov 21st 2016, the Google Chrome Store only allows publishing new apps for the ChromeOS
(see [here](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html)).

If you're using ChromeOS, you can [download Cobit directly from the Google Chrome Store](https://chrome.google.com/webstore/detail/cobit-bitcoin-wallet/ekmoebjckeoclfjejgbiofbcbjdgcahc).

Otherwise, download *and extract* [cobit-chrome-extension.zip](https://github.com/cobit-wallet/cobit/releases/download/v0.1.0-alpha/cobit-chrome-extension.zip),
open Chrome, go to `Tools -> Extensions`, check `[✔] Developer mode` on the top right,
click `Load unpacked extension`, navigate to the extracted directory and click `Okay`.

If you're upgrading from a previous version: replace the files in the previous directory, go to `Tools -> Extensions` and click `Reload` under Cobit.
Loading the extension from a different location will result in separate storage and wallets.

## NPM

In-browser interface, currently supported on Linux only.

    $ npm install -g cobit && cobit

## iOS, Mac and Windows Mobile

Coming soon! Let us know that you're waiting so we'll hurry it up: [iOS](https://github.com/cobit-wallet/cobit/issues/2), [Mac](https://github.com/cobit-wallet/cobit/issues/4), [Windows Mobile](https://github.com/cobit-wallet/cobit/issues/3).