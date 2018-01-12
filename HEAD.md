To use the latest HEAD version of Parcel, paste each line:

```
# (windows) clone
mkdir C:\tmp\parcel
cd C:\tmp\parcel 
git clone https://github.com/parcel-bundler/parcel head
cd head

# (windows) update
cd C:\tmp\parcel\head
git stash
git checkout master
git pull
npm i
npm test

# (unix) clone
pushd . ; mkdir -p /tmp/parcel/head/ && cd /tmp/parcel/head/.git 2>/dev/null || git clone https://github.com/parcel-bundler/parcel /tmp/parcel/head && cd /tmp/parcel/head/.git ; popd

# (unix) update
pushd . ; cd /tmp/parcel/head/ ; npm unlnk ; yarn unlink ; git stash && git checkout master && git pull && npm i && npm link && yarn link ; popd

# use
cd your/project/somewhere
npm link parcel-bundler
yarn link parcel-bundler

# (unix) verify node_modules/.bin/parcel points to /tmp/parcel/head/bin/cli.js
realpath node_modules/.bin/parcel

# (windows) verify node_modules/.bin/parcel points to C:\tmp\parcel\head\bin\cli.js

# this should print the latest version of parcel
yarn parcel --version

# (unix) kill all existing parcel instances
ps ax | egrep 'node ' | egrep '[.]bin/parcel ' | awk '{ print $1; }' | xargs kill -9

# (unix) clear cache
rm -rf .cache

# (windows) clear cache
rd /s /q .cache

# run
./node_modules/.bin/parcel --no-cache src/index.html 
```

# branches
To use a feature branch, e.g. shawwn-user-test:

```
# (windows)
cd C:\tmp\parcel\head

# (unix)
cd /tmp/parcel/head

git fetch
git stash
git checkout shawwn-user-test

npm unlink
npm i
npm link

yarn unlink
yarn
yarn link
```

To revert to master branch:

```
# (windows)
cd C:\tmp\parcel\head

# (unix)
cd /tmp/parcel/head

git fetch
git stash
git checkout master

npm unlink
npm i
npm link

yarn unlink
yarn
yarn link
```