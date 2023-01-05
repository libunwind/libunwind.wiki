# Maintainer responsibilities:

* Review / Respond / Merge  Pull requests in a timely manner (hopefully sub 1 week).
* Comment on issues when appropriate - however it seems issue tracking is currently only ~50% relevant, much of it is support requests without enough info.
* Keep the contbuild running (currently github Actions).  This is the primary means of testing changes, since it's unlikely a maintainer has more than a single machine / arch.
* Cut a release once per year.

## Merging Standards

* Make sure there are no binary breaking ABI changes, unless going to a new major version.
* Make sure the overall change makes sense
* If multiple people are reviewing / commenting, try and build some consensus. 
* Far less important, but review for style / quality.

But mostly, bias for acceptance as long as the change makes sense, since this is a community project.

## Releases: