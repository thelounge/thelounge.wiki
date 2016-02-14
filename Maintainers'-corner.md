## Release The Lounge

1. Update the [change log](https://github.com/thelounge/lounge/CHANGELOG.md) using the template provided in its comments.

2. Find out what part of the version number to increment (`major`, `minor` or `patch`) by reading the [Semantic Versioning document](http://semver.org/).

3. In a terminal, make sure you are on `master` and completely up-to-date with the remote server, then run:
  ```sh
npm version (major|minor|patch) # Updates the version in the `package.json` file, commits it and creates a tag for it.
git push --follow-tags          # Pushes the commit and the tag to the remote server.
```
  **Do not blindly push all tags with `git push --tags`.** `--follow-tags` will not push *all* the local tags, only the one referenced by commits which are pushed with the git push.

4. Go to the [release list](https://github.com/thelounge/lounge/releases), click on the new tag, then on "Edit tag", and copy/paste the change log entry to the new release title and description.

5. That's all! After pushing the tag, Travis CI will build and, if successful, publish it to the [npm package](https://www.npmjs.com/package/thelounge).

Don't forget to thank the PR authors in a commit comment!

## Protected branches

`master` is a protected branch on all repositories of the organization: force pushing is disabled and they cannot be deleted.<br>
[More details here](https://help.github.com/articles/about-protected-branches/).

For management purposes, here are the repositories when protecting `master` has been enabled:

- [x] [thelounge/lounge](https://github.com/thelounge/lounge)
- [x] [thelounge/thelounge.github.io](https://github.com/thelounge/thelounge.github.io)
