### Install XCode Command Line Tools
```shell
xcode-select --install
```

### Install Homebrew
```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Install [DNSMasq](http://www.thekelleys.org.uk/dnsmasq/doc.html)

The end result here is that any DNS request ending in `.dev` reply with the IP address `127.0.0.1`:
```shell
brew install dnsmasq
echo 'address=/.dev/127.0.0.1' > $(brew --prefix)/etc/dnsmasq.conf
echo 'listen-address=127.0.0.1' >> $(brew --prefix)/etc/dnsmasq.conf
echo 'port=35353' >> $(brew --prefix)/etc/dnsmasq.conf
```

Symlink a launchd plist to `~/Library/LaunchAgents` and start:
```shell
ln -sfv $(brew --prefix dnsmasq)/homebrew.mxcl.dnsmasq.plist ~/Library/LaunchAgents
launchctl load -Fw ~/Library/LaunchAgents/homebrew.mxcl.dnsmasq.plist
```

With DNSMasq running, configure OS X to use your local host for DNS queries ending in `.dev`:
```shell
sudo mkdir -v /etc/resolver
sudo bash -c 'echo "nameserver 127.0.0.1" > /etc/resolver/dev'
sudo bash -c 'echo "port 35353" >> /etc/resolver/dev'
```