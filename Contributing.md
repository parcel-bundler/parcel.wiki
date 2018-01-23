Thanks for contributing to Parcel! We're quite open to new feature requests, or any work you want to do.

We tend to hang out in the #contributors channel on our public Slack:

https://slack.parceljs.org/

If you need any help or want someone to set up the workspace with you and get you stepping through code in your IDE, ping @shawwn or make some noise in #contributors. Don't be afraid to speak up!

# Handy notes for new contributors

**NOTE:** `PARCEL_WORKERS=0` is handy for debugging, because all code will run on the main thread. You can then place breakpoints in Asset code. (Normally these breakpoints won't trigger, because the code executes in a subprocess.)

**NOTE:** When developing plugins or new Asset types, run with `--no-cache` (or pass `noCache: true` to `Bundler` options). Parcel uses caching by default, but during development you'll normally pass incomplete results into the cache. This can leave you wondering why you're constantly seeing old results.

Here's a brief, informal explanation of the overall design of Parcel. It might help you get oriented.

<img src="https://user-images.githubusercontent.com/59632/35305495-1452989e-005f-11e8-8b04-83149d30d2d9.png" width="60%" height="60%">