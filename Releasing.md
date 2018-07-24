How to build and publish new popoway-me release.

### Prerequisites

### Build

### Publish

### Final Check

### Major Releases

Synchronize major changes in popowayCloud:
```
$ wget https://github.com/popoway/popoway-me/archive/vX.Y.x.zip
$ unzip vX.Y.x.zip
$ mv popoway-me-X.Y.x X.Y.x
$ rm current-stable
rm: remove symbolic link `current-stable'? y
$ ln -s X.Y.x current-stable
$ ls -l current-stable
lrwxrwxrwx 1 nginx nginx 5 Jul 24 07:29 current-stable -> X.Y.x
$ touch -t YYMMDDhhmm X.Y.x // in case modification date is corrupted
```