![](https://explorer.forcenetwork.io/images/logo.png) 

The Force wallet will normally download the blockchain from the network by syncing with the other clients. The first time that Force is run, full synchronization could take much time. Fortunately, this process can be speeded up substantially by use of these simple methods.

# Use a bootstrap file

## Download the bootstrap file
The blockchain bootstrap file can be downloaded from the official [[Force Explorer]](https://explorer.forcenetwork.io/) (**Latest Blockchain** link in the right bottom corner of the page).

Then extract the file and rename it **bootstrap.dat**.

## Copy the bootstrap file to the Force data directory
Before downloading the **bootstrap** file, you will need to copy it to the correct location on your computer. If you have never used the Force software before, please start it once and then exit to create the required data directories. If the data directories already exist, please ensure that the Force software is not running.

**Place the bootstrap.dat file into the Force data folder. The location of this folder depends upon your platform.**

### For Windows users
Open explorer, and type into the address bar:

`%APPDATA%\Force` (C:\Users\ _yourusername_ \AppData\Roaming\Force)

### For OSX users
Open the Finder by pressing [shift] + [cmd] + [g] and then enter:

`~/Library/Application/Support/Force`

### For Linux users
The directory is hidden in your User folder. Go to:

`/home/yourusername/.Force`

## Import the blockchain
To import the bootstrap file, simply start the Force wallet. When the wallet appears, you should see the text “Importing blocks...” in the lower left corner of the wallet. This process should take about 20 minutes, and after this, the client will begin to download the most recent blocks that were not in the bootstrap.dat file.

# Nodes update
You could update your **Force.conf** in the Force folder by editing it and adding at the bottom of the file [[this nodes list (Addnode)]](https://explorer.forcenetwork.io/network) using the format

addnode=IP

addnode=IP2

addnode...

Restart the wallet after editing it.

# Repair wallet balance
If needed run a ''_repairwallet_'' command in debug console to restore addresses balances in the wallet.

_Help> Debug window > Console_

`repairwallet`

# Is this safe?
Yes, the above method is safe. The download contains only the raw blockchain data and the client verifies this when it is imported. Do not download the blockchain from unofficial sources.