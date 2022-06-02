
https://github.com/photoprism/photoprism/tree/develop/docker
```
git clone https://github.com/photoprism/photoprism.git
cd photoprism
make all install DESTDIR=/opt/photoprism/build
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
export GOBIN=$GOPATH/bin
```
Then
```
source ~/.profile
```
Installing a few deps (not sure if needed)
```
apt install libc6-dev libssl-dev libxft-dev libhdf5-serial-dev libpng-dev libheif-examples librsvg2-bin libx264-dev libx265-dev libnss3 libfreetype6 libfreetype6-dev libfontconfig1 libfontconfig1-dev
```
Note : *libzmq3-dev* is throwing an error... 

Now it's built, let's run...

```
mv /opt/yunohost/photoprism/build/sbin/gosu /usr/local/sbin/gosu &&     chown root:root /usr/local/sbin/gosu &&     chmod 755 /usr/local/sbin/gosu
```
https://github.com/photoprism/photoprism/issues/418

Apparently I now need to run `make install` before `./bin/photoprism start`


