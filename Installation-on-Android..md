## Install Termux.
To get started you'll need to have Termux installed on your device. We recommend getting it from [here](https://github.com/termux/termux-app/releases).

Notes: _Do **NOT** install the variant on the PlayStore, it is out-of-date and no longer maintained._

## Setup Termux.
Once you've installed Termux and confirmed it's **_NOT_** the playstore variant you can open the app and run the following commands in succession; 
* `pkg update && pkg upgrade -y` 
* `termux-setup-storage`

## Download and run _install.sh._
Once the aformentioned steps have been completed, run the following, final command; 
* `clear; curl -s -L https://raw.githubusercontent.com/hemiipatu/YoutubedlpTermux/master/install.sh | bash`

If you've done everything right you can now open the YouTube app, chose a video and underneath it _"share"_ to Termux. The rest is self explanatory.

Notes: _You can use a URL shortner to replace the above one to make it easier to type._