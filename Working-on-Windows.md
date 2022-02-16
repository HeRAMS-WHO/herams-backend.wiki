#

While working on windows is not optimal in any case, there are some methods which will make it acceptable.
This guide is intended to show the steps required to reach this state of acceptable-ness.

## Prerequisites
- Set up WSL2 (any distro should be fine, I use Ubuntu)
- Set up Docker Desktop
- Make sure you can run docker commands inside WSL
- Install VS Code https://code.visualstudio.com/

## Install X server
- Go to https://sourceforge.net/projects/vcxsrv/ and follow the instructions.
- Open your startup folder
  - Press `Win + R`
  - Type `shell:startup`
- Create a new file called `config.xlaunch` (any other name with that extension should work)
- Put the content below inside the file
```xml
<?xml version="1.0" encoding="UTF-8"?>
<XLaunch
    WindowMode="MultiWindow"
    ClientMode="NoClient"
    Display="1"
    Clipboard="True"
    ClipboardPrimary="True"
    Wgl="True"
    DisableAC="True"
/>
```

Now on every launch you should see the icon for the X server. Note that it does not have authorization enabled, but the Windows Firewall will block connections to it.
Next step is to allow connections from WSL.

- Open Advanced Windows Firewall Settings and set up a rule to allow tcp and udp inbound connections to ports `6000-6010` from IP `172.0.0.0/8`
- Afterwards output from powershell command `Get-NetFirewallRule -All | Where { $_.Name -Match 'vcxsrv' }` should look something like this:

```powershell
Name                  : TCP Query User{E1A95C3B-4C02-4F3F-8390-E2C9729B4815}C:\program files\vcxsrv\vcxsrv.exe
DisplayName           : VcXsrv windows xserver
Description           : VcXsrv windows xserver
DisplayGroup          :
Group                 :
Enabled               : True
Profile               : Private, Public
Platform              : {}
Direction             : Inbound
Action                : Allow
EdgeTraversalPolicy   : Allow
LooseSourceMapping    : False
LocalOnlyMapping      : False
Owner                 :
PrimaryStatus         : OK
Status                : The rule was parsed successfully from the store. (65536)
EnforcementStatus     : NotApplicable
PolicyStoreSource     : PersistentStore
PolicyStoreSourceType : Local

Name                  : UDP Query User{400FAC9A-0E06-4511-AB82-DD2B2D9D5602}C:\program files\vcxsrv\vcxsrv.exe
DisplayName           : VcXsrv windows xserver
Description           : VcXsrv windows xserver
DisplayGroup          :
Group                 :
Enabled               : True
Profile               : Private, Public
Platform              : {}
Direction             : Inbound
Action                : Allow
EdgeTraversalPolicy   : Allow
LooseSourceMapping    : False
LocalOnlyMapping      : False
Owner                 :
PrimaryStatus         : OK
Status                : The rule was parsed successfully from the store. (65536)
EnforcementStatus     : NotApplicable
PolicyStoreSource     : PersistentStore
PolicyStoreSourceType : Local
```


## Install proper terminal
The native windows terminal emulator doesn't support UTF-8 and is a usability nightmare in general.
- Alacritty is a cross platform terminal emulator, get it from https://alacritty.org/, install the windows version
- Create a shortcut that executes `alacritty -e wsl.exe` (you can test this from `Win + R`)

## Set up WSL environment

### SSH
- Start Alacritty from the shortcut you created
- `sudo apt install keychain ssh-askpass-gnome`
- In your shell RC file (`.bashrc` if you're using bash) put the following lines:
```sh
keychain --nogui
source ~/.keychain/$(hostname)-sh
```
- Generate a new keypair using `ssh-keygen`, pick a strong passphrase, you'll only have to enter it once every session
- Run `echo AddKeysToAgent confirm >> ~/.ssh/config`, this will make SSH add the key to the agent on first use
- Add the new public key to github `cat ~/.ssh/id_rsa.pub` https://github.com/settings/ssh/new
- Restart Alacritty
- Run `ssh git@github.com`, it should ask for your passphrase. You should see a message like this: `You've successfully authenticated, but GitHub does not provide shell access.`
- Run `ssh git@github.com` again, you should get a confirmation prompt, to accept you can press enter; after initially entering the passphrase you'll get a simple prompt for the rest of the session.


## Configure VS Code
// TODO

