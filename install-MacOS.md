# Installing dnscrypt-proxy on macOS

## Overview

### Step 1: Get a root shell

Launch the `Terminal.app` app to get a command-line prompt, then type the following command to get a root shell:

```sh
sudo -s
```

You may have to enter your system password here.

### Step 2: download and run dnscrypt-proxy

Download dnscrypt-proxy here: [dnscrypt-proxy binaries](https://github.com/jedisct1/dnscrypt-proxy/releases/latest).

There are quite a few files here, but `dnscrypt-proxy-macos-*.tar.gz` is the one you want.

So, download this file and extract it wherever you want. In can be in your home directory, in `/Applications`, or wherever you want, really.

It is totally possible to have the executable file in one place, the configuration file in another place, the cache files elsewhere and the log files yet somewhere else. But if this is the first time you install the software, and you don't have any good reasons to makes things more complicated than they should be, just keep everything in the same directory. At least to start with, and to ensure that everything works as expected. Then, go crazy if you like. But please don't change everything before even starting the proxy once, and then complain that "it doesn't work". Start with something boring, and gradually tweak it. If you really need to.

Also, do not change your DNS settings at this point.

In the terminal, go to the directory you just extracted using the `cd` command, i.e. something like:

```sh
cd /Users/bob/dnscrypt-proxy
```

or

```sh
cd /Applications/dnscrypt-proxy
```

The `ls -l` command should print a bunch of files, among which `dnscrypt-proxy` and `example-dnscrypt-proxy.toml`.

Create a configuration file based on the example one:

```sh
cp example-dnscrypt-proxy.toml dnscrypt-proxy.toml
```

And now, for something intense, go to the dnscrypt-proxy directory, and type:

```sh
./dnscrypt-proxy
```

Does it look like it started properly? If not, try to find out why. Here are some hints:

- `dnscrypt-proxy.toml: no such file or directory`: copy the example configuration file as `dnscrypt-proxy.toml` as documented above.
- `not found ELF - not found - Syntax error: ")" unexpected` or something similiar: you didn't downlaod the correct file for your operating system and CPU.
- `listen udp 127.0.0.1:53: bind: permission denied`: you are not using a root shell (see step 1). Use `sudo -s` to get one. Or `su` if `sudo` doesn't exist on your system.
- `listen udp 127.0.0.1:53: bind: address already in use`: something is already listening to the DNS port. Maybe something else, maybe a previous instance of dnscrypt-proxy that you didn't stop before starting a new one.

No errors? Amazing!

Don't close the terminal window yet. We're going to change the system DNS settings.

### Step 3: change the system DNS settings

Open the network preferences pane, and select your device. Most likely `Wi-Fi`. Then, click the `Advanced...` button.

There should be a `DNS` tab. Select it, and click the `-` button to remove all the present addresses. Then click `+` and add this one: `127.0.0.1`.

If you don't feel confident and want to fail over a non-authenticated DNS system just in case dnscrypt-proxy doesn't work, add `1.0.0.1` on a second line, after `127.0.0.1`. You can always remove that line later if everything works fine.

Back to the terminal.

Let's check that everything works by sending a first query using dnscrypt-proxy:

```sh
./dnscrypt-proxy -resolve example.com
```

Looks like it was successfully able to resolve `example.com`? Sweet! Try a few more things: web browsing, file downloads, use your system normally and see if you can still connect without any DNS-related issues.

If anything ever goes wrong and you want to revert everything, open the network preferences pane, and delete all the DNS addresses you manually entered.

### Step 4: Tweak the configuration file

Hit `Control` and `C` in the `dnscrypt-proxy` terminal window to stop it.

You must still be in the `dnscrypt-proxy` directory at this point.

The `dnscrypt-proxy.toml` file has plenty of options you can tweak. Tweak them if you like. But tweak them one by one, so that if you ever screw up, you will know what exact change made this happen.

The message `bare keys cannot contain '\n'` typically means that there is a syntax error in the configuration file.

Type `./dnscrypt-proxy` to start the server, and `Control`-`C` to stop it. Test, tweak, stop, test, tweak, stop until you are satisfied.

Are you satisfied? Good, let's jump to step 5!

### Step 5: install the proxy as a system service

Hit `Control` and `C` in the `dnscrypt-proxy` terminal window to stop the proxy.

Now, register this as a system service (still with `root` privileges):

```sh
./dnscrypt-proxy -service install
```

This assumes that the executable and the configuration file are in the same directory. If you didn't follow these recommendations, you're on your own modifiying the `/Library/LaunchDaemons/dnscrypt-proxy.plist` file to add the required `-config` option.

If it doesn't spit out any errors, this is great! Your Linux distribution is compatible with the built-in installer.

Now that it's installed, it can be started:

```sh
./dnscrypt-proxy -service start
```

Done!

Want to stop the service?

```sh
./dnscrypt-proxy -service stop
```

Want to restart the currently running service after a configuration file change?

```sh
./dnscrypt-proxy -service restart
```

Want to uninstall the service?

```sh
./dnscrypt-proxy -service uninstall
```

Want to check that DNS resolution works?

```sh
./dnscrypt-proxy -resolve example.com
```

Want to completely delete that thing?

Delete the directory. Done.

### Upgrading

In order to install a new version, just replace the executable file (`dnscrypt-proxy`) with the new version, and restart the service.

### Controlling dnscrypt-proxy usage from the menu bar

[Bitbar](https://getbitbar.com/) is a really nice tool to add very useful features to your macOS menu bar.

This includes [dnscrypt-proxy switcher](https://getbitbar.com/plugins/Network/dnscrypt-proxy-switcher.10s.sh) to control dnscrypt-proxy usage from the menu bar.

So you can keep dnscrypt-proxy always running as a background service, and just toggle it on and off using this menu bar tool.

### `127.0.0.1:53: bind: address already in use`

`mDNSResponder` listens to port 53 when applications using the native hypervisor run. Docker is an example of an application using this.

`mDNSResponser` also listens to port 53 when Internet sharing has been enabled.

This is quite annoying, because at the same time, OSX doesn't allow specifying a specific port for DNS queries. And `mDNSResponder`'s DNS proxy listens to all IPs, effectively preventing another local resolver or proxy from running.

Fortunately, `mDNSResponder`'s DNS proxy can be disabled in its configuration file: `/System/Library/LaunchDaemons/com.apple.mDNSResponder.plist`

Change

```xml
                <key>com.apple.mDNSResponder.dnsproxy</key>
                <true/>
```

to

```xml
                <key>com.apple.mDNSResponder.dnsproxy</key>
                <false/>
```

But that file being in `/System`, changing it requires [disabling SIP](http://apple.stackexchange.com/questions/208478/how-do-i-disable-system-integrity-protection-sip-aka-rootless-on-os-x-10-11).

Another workaround is to listen to a different port, and use a local firewall rule to redirect port 53 to it.
