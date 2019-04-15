# Man in the middle proxy

### Prepare Apple OS Mojave environment
```
xcode-select --install
sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
```
### Install PyEnv and python 3.6.5
```
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
pyenv install 3.6.5
pyenv shell 3.6.5
```

### Install Mitmproxy
```
export p3=`which python3.6`
mkvirtualenv --no-site-packages --python=$p3 mitmproxy
pip3 install mitmproxy
```
### Run Mimproxy
```
sudo mitmproxy --showhost -w out.mitm
```
### Use proxy
```
Open Network preferences in the Mac
In the active network connection click advanced
Proxies
Check Web proxy (Http) 👍 
Server: 127.0.0.1 port 8080 
```
### Install Certificate
```
http://mitm.it/
```
### Analyse using web
```
sudo  mitmweb --mode transparent --web-port 9090 
```
