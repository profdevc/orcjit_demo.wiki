## build glibc
```
cd Downloads
wget http://ftp.gnu.org/pub/gnu/glibc/glibc-(version of glibc).tar.gz
tar xzf glibc-(version of glibc).tar.gz
mkdir glibc-build
cd glibc-build
../glibc-(version of glibc)/configure --prefix=/usr/local/lib/glibc-(version of glibc) --with-tls --enable-add-ons=nptl
make
(sudo) make install
```
## link specific glibc version to your project
```
# add sentence below to your CMakeLists.txt
set_target_properties(${PROJECT_NAME} PROPERTIES LINK_FLAGS "-Wl,--rpath=/usr/local/lib/glibc-(version of glibc)/lib -Wl,--dynamic-linker=/usr/local/lib/glibc-(version of glibc)/lib/ld-(version of glibc).so")
# or the same sentence to your command line
gcc/g++ ... -Wl,--rpath=/usr/local/lib/glibc-(version of glibc)/lib -Wl,--dynamic-linker=/usr/local/lib/glibc-(version of glibc)/lib/ld-(version of glibc).so ...
```
then you will build your target. But when run it, maybe error eccours like  
```
./{your target}: error while loading shared libraries: libstdc++.so.6: can not open shared object file: No such file or directory
```
to solve this, type ```ldd {your target}``` in command line, and it shows .so that your target need. For those .so files that don't point to your glibc path, like 
```
libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6
```
copy them from where they are located to your glibc path by ```(sudo) cp```, for example
```
cd /usr/local/lib/glibc-(version of glibc)/lib
sudo cp /usr/lib/x86_64-linux-gnu/libstdc++.so.6 ./
```

and then run your target, you should get what you want.  
  
 Good luck

## Ref
[How to build and use glibc for Kernel Mode Linux](http://web.yl.is.s.u-tokyo.ac.jp/~tosh/kml/how_to_build_and_use_glibc.html)