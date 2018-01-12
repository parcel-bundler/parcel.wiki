To use the latest HEAD version of Parcel, paste each line:

```
# clone
pushd . ; mkdir -p /tmp/parcel/head/ && cd /tmp/parcel/head/.git 2>/dev/null || git clone https://github.com/parcel-bundler/parcel /tmp/parcel/head && cd /tmp/parcel/head/.git ; popd

# update
pushd . ; cd /tmp/parcel/head/ ; yarn unlink ; git stash && git checkout master && git pull && yarn && yarn link ; popd

# use
cd your/project/somewhere
yarn && yarn link parcel-bundler

# verify: this should print /tmp/parcel/head/bin/cli.js
realpath "$(yarn which parcel | grep ^/)"  

# verify: this should print the latest version of parcel
yarn parcel --version

# kill all existing parcel instances
ps ax | egrep 'node ' | egrep '[.]bin/parcel ' | awk '{ print $1; }' | xargs kill -9

# run and open in browser:
rm -rf .cache && yarn parcel --no-cache src/index.html & sleep 5 && open http://localhost:1234 && fg
```