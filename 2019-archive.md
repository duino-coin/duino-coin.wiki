# Archive of the old wikis from the beginning of Duino-Coin - summer of 2019
These wikis are only here for nostalgic reasons, to see how Duino-Coin looked like back in the day :)

## Main page

### Welcome to the official duino-coin wiki! <br>
Step by step instructions have been moved to [Getting Started page](https://revoxhere.github.io/duino-coin/getting-started) on our website.

If you're looking for older tutorials however:
* Video tutorial for Alpha 4-6 with english subtitles: <br> [![Video tutorial](https://i.imgur.com/0cYl5dr.png)](https://www.youtube.com/watch?v=E9ZP68wvxwo "Video tutorial")

* Text-tutorials for Alpha 1-3 (Being updated!):

  * [**Using the wallet**](https://github.com/revoxhere/duino-coin/wiki/Using-the-wallet) _by [Furim](https://github.com/Furim)_
  * [**Preparing the Arduino**](https://github.com/revoxhere/duino-coin/wiki/Preparing-the-Arduino) _by [revox](https://github.com/revoxhere)_
  * [**Using the Arduino miner**](https://github.com/revoxhere/duino-coin/wiki/Using-the-Arduino-miner!) _by [revox](https://github.com/revoxhere)_
<br>

## Wallet

### First step

[Click here to download latest release for your OS.](https://github.com/revoxhere/duino-coin/releases)

![](https://i.imgur.com/eTHcfUm.png)

At the time the Wiki was written, it was `Pre-Alpha 2`. I'm using Windows, so I download `Pre-Alpha-2-windows.zip` release.

***
### Second Step 

Unzip the archive. You should see two apps named `Miner.exe` and `Wallet.exe` _(if you chose Windows version)_.

![](https://i.imgur.com/1hnp25x.png)

Launch app named `Wallet.exe`. If you need help about using the `Miner.exe`, check out [this wiki page](https://github.com/revoxhere/duino-coin/wiki/).

***
### Third step

Wallet will automatically connect to the server. If you're a first timer you probably don't have account.
In order to make one, type `n` and click `Enter`.

![](https://i.imgur.com/TPp4jsy.png)

Write your username, then password and confirm password. The account should be successfully created.

![](https://i.imgur.com/o8J9Vr7.png)

After that, do what it says - restart the wallet. Then type `y` (to login) and submit your account credentials.
If everything goes right, you should se main wallet window. 

![](https://i.imgur.com/yNlefps.png)

There you can check your current account balance.

***
## Sending Funds
### First step

Type `y` in main wallet window to initiate sending funds protocol.

![](https://i.imgur.com/jfzHz21.png)

### Second step

Provide information about how much and who to you want to send funds.

![](https://i.imgur.com/isSK8xB.png)

If everything works as intended, the funds should be transfered.

#### There you have it, now you know how to use the **duino-coin wallet!**

## Arduino Mining

### First step

If you haven't already, [download Arduino IDE](https://www.arduino.cc/en/main/software) for your OS and install it.

![](https://i.imgur.com/KixSFmS.png)

***
### Second Step 

Download/copy [Arduino Miner Code](https://github.com/revoxhere/duino-coin/blob/master/Arduino_code/Arduino_code.ino) (or download latest [release](https://github.com/revoxhere/duino-coin/releases) containing Arduino Code). Open it using Arduino IDE and connect Arduino to your computer. Select your arduino board, COM port and click `Upload`.

![](https://i.imgur.com/aotfHaS.png)

#### Your Arduino board should be now prepared to start mining duino-coins. Read `Using the miner` wiki to get start mining. 

## PC Mining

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