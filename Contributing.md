> **See https://github.com/parcel-bundler/parcel/blob/master/CONTRIBUTING.md for latest**

Thanks for contributing to Parcel! We're quite open to new feature requests, or any work you want to do.

You can also ask questions at https://github.com/parcel-bundler/parcel/discussions.

If you need any help or want someone to set up the workspace with you and get you stepping through code in your IDE, don't be afraid to speak up!

## Notes for new contributors

**NOTE:** `PARCEL_WORKERS=1` is handy for debugging, because all code will run on the main thread. You can then place breakpoints in Asset code. (Normally these breakpoints won't trigger, because the code executes in a subprocess.)

**NOTE:** When developing plugins or new Asset types, run with `--no-cache` (or pass `cache: false` to `Bundler` options). Parcel uses caching by default, but during development you'll normally pass incomplete results into the cache. This can leave you wondering why you're constantly seeing old results.

Here's a brief, informal explanation of the overall design of Parcel. It might help you get oriented.

<img src="https://user-images.githubusercontent.com/59632/35305495-1452989e-005f-11e8-8b04-83149d30d2d9.png" width="80%" height="80%">