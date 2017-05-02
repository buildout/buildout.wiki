=================================================
Bootstrapping, Upgrading and Pinning improvements
=================================================

There are a number of issues having to do with buildout and it's
requirements that were exacerbated by recent addition of setuptools
dependencoies.

https://github.com/buildout/buildout/issues/384

https://github.com/buildout/buildout/issues/382

https://github.com/buildout/buildout/issues/381

https://github.com/buildout/buildout/issues/379

https://github.com/buildout/buildout/issues/336

https://github.com/buildout/buildout/issues/312

https://github.com/buildout/buildout/issues/306

... And probably others.

To try to summarize:

- We've had a lot of problems with the traditional bootstrapping
  script.  Tp the point that we've been leaning towards telling people
  that they should just install buildout and use it, generally in a
  virtualenv.

- Using buildout installed with pip tends to inject site-packages and
  similar into the path in ways that makes it hard to know what's
  importable.  This can be mitigated to some degree by keeping a
  virtualenv that just has buildout and it's dependencies, however,
  many users probably don't understand this approach, and anyway, it
  has problems too.

- Version pinning currently pins versions not controlled by buildout
  (I think, I'm not sure).

Proposed changes:

- When bootstrapping, install eggs for buildout and it's dependencies
  in the eggs directory, even if they're installed elsewhere as non
  eggs.  Install eggs even if the packages are in the current
  environment as non eggs.

- When version pinning or checking for picked versions, only consider
  packages installed in the eggs directory.

- When upgrading, only consider packages installed in the eggs
  directory and, of those, consider all buildout (transitive)
  dependencies.  And don't even check if the buildout script is non-local.

- When generating scripts, include develop eggs and eggs from the eggs
  directories first.
