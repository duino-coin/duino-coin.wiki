### First step

[Click here to download latest release for your OS.](https://github.com/revoxhere/duino-coin/releases)

![](https://i.imgur.com/eTHcfUm.png)

At the time the Wiki was written, it was `Pre-Alpha 2`. I'm using Windows, so I download `Pre-Alpha-2_windows.zip` release.

***
### Second Step 

Unzip the archive. You should see two apps named `Miner.exe` and `Wallet.exe` _(if you chose Windows version)_.

![](https://i.imgur.com/a4vEyR9.png)

Launch app named `Miner.exe`. If you need help about using the `Wallet.exe`, check out [this wiki page](https://github.com/revoxhere/duino-coin/wiki/Using-the-wallet).

***
### Third step

Miner will automatically scan available serial ports. When it's done, it will display ones that were found. Enter COM port number of your Arduino. In my case it was COM8. (If you don't know which one is your Arduino, check out [this](https://www.mathworks.com/help/supportpkg/arduinoio/ug/find-arduino-port-on-windows-mac-and-linux.html) page).

![](https://i.imgur.com/0x8e1bV.png)

Then, press `Enter`.

### Fourth step

Miner will automatically connect to the server (official pool). If you're a first timer you probably don't have account.
In order to make one, type `n` and click `Enter`.
Then write your username, password and confirm password. The account should be successfully created.

![](https://i.imgur.com/fmqBAzi.png)

Restart the miner, and login by selecting `y` (to login) instead of `n` (to register) in login window.

![](https://i.imgur.com/PN3uEIT.png)

If you've done everything correctly (and [prepared the Arduino!](https://github.com/revoxhere/duino-coin/wiki/Preparing-the-Arduino)) the miner will start mining. 
You can check your account balance using `Wallet.exe`. If you need help with that, check out [this](https://github.com/revoxhere/duino-coin/wiki/Using-the-wallet) wiki page.

#### Happy mining! :smile: