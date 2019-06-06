# merge the released version to debian branch

```sh
git fetch
git checkout debian
git merge v0.2.1
git push
```
# update `debian/changelog`

```
dch -i
# our version should be 0.2.1-1~jdcloud1, 0.2.1-1~jdcloud2, ...
# edit file, and save
```

# build the package in docker(i386)

```sh
$ docker run -it -v $HOME:/ws lidaobing/debian-stretch-i386
docker# cd /ws/workspace/jdcloud/jdcloud-sdk-cpp-signer
docker# dpkg-checkbuilddeps 
dpkg-checkbuilddeps: error: Unmet build dependencies: cmake pkg-config libssl-dev uuid-dev
docker# apt install cmake pkg-config libssl-dev uuid-dev
docker# git clean -fxd # clear env
docker# debuild/rules get-orig-source # download source
docker# debuild
docker# apt install alien
docker# cd ..
docker# alien -r libjdcloud-signer0_0.2.1-1~jdcloud1_i386.deb
docker# alien -r libjdcloud-signer-dev_0.2.1-1~jdcloud1_i386.deb
docker# exit
$ # upload rpm, deb file to github
```

# build the package in docker(amd64)

```sh
$ docker run -it -v $HOME:/ws lidaobing/debian-stretch-amd64
docker# cd /ws/workspace/jdcloud/jdcloud-sdk-cpp-signer
docker# dpkg-checkbuilddeps 
dpkg-checkbuilddeps: error: Unmet build dependencies: cmake pkg-config libssl-dev uuid-dev
docker# apt install cmake pkg-config libssl-dev uuid-dev
docker# git clean -fxd # clear env
docker# debuild/rules get-orig-source # download source
docker# debuild
docker# apt install alien
docker# cd ..
docker# alien -r libjdcloud-signer0_0.2.1-1~jdcloud1_amd64.deb
docker# alien -r libjdcloud-signer-dev_0.2.1-1~jdcloud1_amd64.deb
docker# exit
$ # upload rpm, deb file to github
```



