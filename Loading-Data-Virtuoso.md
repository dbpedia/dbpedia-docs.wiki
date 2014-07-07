# Install Virtuoso

**Option 1** (standard debian based distributions)
(note that it might be an old version)
```console
$sudo apt-get install virtuoso-opensource virtuoso-server
```
**Option 2** (LOD2 stack packages, usually latest version)
(See [this page](http://wiki.lod2.eu/display/LOD2DOC/Installation+of+a+local+LOD2+stack) for more options)
```console
# download the repository package 
$ wget http://stack.lod2.eu/lod2stable-repository.deb
# install the repository package 
$ sudo dpkg -i lod2stable-repository.deb
# update the repository database 
$ sudo apt-get update
# install lod2-virtuoso-opensource
sudo apt-get install lod2-virtuoso-opensource
```
