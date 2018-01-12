To use the latest HEAD version of Parcel, paste each line:

```
# clone
pushd . && mkdir -p /tmp/parcel/head/ && cd /tmp/parcel/head/.git || git clone https://github.com/parcel-bundler/parcel /tmp/parcel/head && cd /tmp/parcel/head/.git ; popd

# update
cd /tmp/parcel/head/ && yarn unlink && git stash && git checkout master && git pull && yarn && yarn link && yarn test

# use
cd your/project/somewhere
yarn && yarn link parcel-bundler

# this should print /tmp/parcel/head/bin/cli.js
realpath "$(yarn which parcel | grep ^/)" 

# kill all existing parcel instances
ps ax | egrep 'node ' | egrep '[.]bin/parcel ' | awk '{ print $1; }' | xargs kill -9

# run and open in browser:
rm -rf .cache && yarn parcel --no-cache src/index.html & sleep 5 && open http://localhost:1234 && fg
```