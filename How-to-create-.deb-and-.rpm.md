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

# build the package in docker

```
$ docker run -it -v $HOME:/ws lidaobing/debian-stretch-i386
$ cd /ws/workspace/jdcloud/jdcloud-sdk-cpp-signer
$ 
```
