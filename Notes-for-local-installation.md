
https://github.com/photoprism/photoprism/tree/develop/docker
```
git clone https://github.com/photoprism/photoprism.git
cd photoprism
make all install DESTDIR=/opt/photoprism
```

Go is missing, installing go
```
curl -O https://dl.google.com/go/go1.18.3.linux-amd64.tar.gz
tar xvf go1.18.3.linux-amd64.tar.gz
sudo chown -R root:root ./go
sudo mv go /usr/local
nano ~/.profile
```
Add to the file : 
```
export GOPATH=$HOME/work
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
```
Then
```
source ~/.profile
```

Dep is missing, make: *** [Makefile:161: dep-go] Error 1, checking makefile at line 161

