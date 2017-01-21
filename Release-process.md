The following steps should be executed when ready to publish a new release.

# Update change log

Update the change log, if necessary.  If updates are made, the commit message

```
Prepare for #.#.# release
```

is recommended, where `#.#.#` is the version to be released (i.e. the package version after bumping; see next step).

# Bump version

Bump the package version by running the command:

```
$ npm version <type> -m "Bump version to %s"
```

where `<type>` is the version segment to bump (e.g. `major`, `minor`, etc.).

# Push previous commits and tags

The previous commands create new commits.  In addition, the `npm version` command creates a new tag.  Push these to the remote by running the command:

```
$ git push && git push --tags
```

# Publish

If you are not already logged in to the npm registry, do so now:

```
$ npm login
```

Finally, publish the new module by running the command:

```
$ npm publish
```