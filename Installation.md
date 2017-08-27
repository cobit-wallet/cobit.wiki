# Android

[Download from the Google Play Store.](https://play.google.com/store/apps/details?id=com.cobit)

Alternatively, you can download `android-release-unsigned.apk` from our [release pages].

# Linux

Download [Cobit-linux.zip](#), extract it and double-click `Cobit Bitcoin Wallet` inside the folder.

Note: the initial start-up time might be slow. Be patient.

# Windows

Download [Cobit-win64.zip](#), extract it and double-click `Cobit.exe` inside the folder.

Note: the initial start-up time might be slow. Be patient.

# Chrome app

As of Nov 21st 2016, the Google Chrome Store allows publishing new apps for the ChromeOS only.
Apps that existed before that can still issue updates, but no new apps can be published for Linux/Mac/Windows.

If you're using ChromeOS, you can [download Cobit directly from the app store](https://chrome.google.com/webstore/detail/cobit-bitcoin-wallet/ekmoebjckeoclfjejgbiofbcbjdgcahc).

If not, you can load the app into Chrome manually.
Download [cobit-chrome-extension.zip](#) and extract it.
Then open Chrome, go to `Tools -> Extensions`, check `[✔] Developer mode` on the top right,
click `Load unpacked extension`, navigate to the extracted directory and click `Okay`.

# NPM (in-browser interface)

    $ sudo npm install -g cobit && cobit

# From source

    $ git clone https://github.com/cobit-wallet/cobit
    $ npm run apply:cobit
    
    # in-browser interface
    $ npm run build:www && npm start

    # Android emulator
    $ npm run start:android

    # iOS emulator
    $ npm run start:ios

    # nwjs
    $ npm run start:desktop

    # Chrome
    $ (cd chrome-app && make) # --> chrome-app/cobit-chrome-extension.zip
