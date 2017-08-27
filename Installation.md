## Android

[Download from the Google Play Store.](https://play.google.com/store/apps/details?id=com.cobit)

Alternatively, you can download [android-release-unsigned.apk](#) and install it manually.

## Linux

Download [Cobit-linux.zip](#), extract it and double-click `Cobit Bitcoin Wallet` inside the folder.

Note: the initial start-up time might be slow. Be patient.

## Windows

Download [Cobit-win64.zip](#), extract it and double-click `Cobit.exe` inside the folder.

Note: the initial start-up time might be slow. Be patient.

## NPM

~~Cross-OS~~ Currently Linux only, in-browser interface.

    $ sudo npm install -g cobit && cobit

## Chrome app

As of Nov 21st 2016, the Google Chrome Store only allows publishing new apps for the ChromeOS
(see [here](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html)).

If you're using ChromeOS, you can [download Cobit directly from the Google Chrome Store](https://chrome.google.com/webstore/detail/cobit-bitcoin-wallet/ekmoebjckeoclfjejgbiofbcbjdgcahc).

Otherwise, download and extract [cobit-chrome-extension.zip](#),
open Chrome, go to `Tools -> Extensions`, check `[✔] Developer mode` on the top right,
click `Load unpacked extension`, navigate to the extracted directory and click `Okay`.

## iOS and Windows Mobile

Coming soon! Let us know that you're waiting so we'll hurry it up: [iOS](#), [Windows Mobile](#).

## From source

    $ git clone https://github.com/cobit-wallet/cobit
    $ npm run apply:cobit
    $ npm run build:www
    $ npm start
