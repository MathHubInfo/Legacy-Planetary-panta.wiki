# Prerequisites
## apache
download apache2 from <https://httpd.apache.org/>  
download `apr` from `apr-util` from <http://apr.apache.org/download.cgi> and unpack them _(without the version numbers)_ into the apache subfolders `scrlib/apr` and `scrlib/apr-util`  
```
./configure --prefix=PREFIX --with-included-apr
```
"PREFIX" is the basepath where apache will be installed, if it is undefined the default is `/usr/local/apache2`  
```
make
sudo make installhttps://github.com/KWARC/planetary_panta/search?utf8=%E2%9C%93&q=localmh
```

## mysql
follow these [instructions](http://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/#apt-repo-fresh-install) to install mysql  


