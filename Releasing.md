How to build and publish new popoway-me release. (tentative)

### Prerequisites
1. update version date in `release-notes.md`  
2. merge release branch into master

### Build
1. make sure you're on `master`
2. install node modules: `npm i`
3. build the project: `grunt dev`, `grunt beta`, or `grunt dist`, depending on the branch you would like to build
4. test the web build, and check version in lower-left corner
5. make sure that `dist/manifest.appcache` contains version `X.Y.x` and the release date
6. [draft a new release](https://github.com/popoway/popoway-me/releases/new) as `popoway-me vX.Y.x`
7. paste release notes there, strip trailing spaces in them, to prevent extra newlines
8. save the draft
9. add a signed git tag `vX.Y.x`

### Publish
⚠️ __you cannot abort the _beta_ or _major_ release after any of steps below__

#### Master Snapshots (debug)
1. run `npm start`
2. open `http://localhost:3000`

#### Beta Releases
1. push `gh-pages`
2. the new Beta becomes available [online](https://beta.popoway.me/me.main.html) and for auto-update
3. publish the release with tag `vX.Y.x`, and check _pre-release_ option
4. users can download this release

#### Major Releases
1. update [release-notes.md](https://github.com/popoway/popoway-me/blob/master/release-notes.md)
2. push `release`
3. publish the release with tag `vX.Y.x`
4. users can download this release
5. Synchronize major changes in popowayCloud:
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
6. go to [Cloudflare Dashboard](https://dash.cloudflare.com/acb3cb10c5da09ce597db094d0172dfa/popoway.me/caching) and purge cache
7. at this point, this release becomes available online and for auto-update

### Final Check
1. go to [popoway.me](https://popoway.me/) or [beta.popoway.me](https://beta.popoway.me/), wait for updater, refresh the page and check app version
2. update desktop apps and check versions

### After release
1. merge `release` into `master`
2. close all fixed [issues](https://github.com/popoway/popoway-me/issues) for this milestone
3. reset package flag to `develop`
4. for Major Releases only: delete the release from [TODO](https://github.com/popoway/popoway-me/wiki/TODO)
