If you land on this project after visiting the original project, [Shout](https://github.com/erming/shout), you might be wondering which version to choose, what are the differences between the two projects, is it worth switching, ...

This page only gathers the technical differences between the two projects. It is a summary of the features and improvements added on The Lounge. For a more comprehensive and detailed list, take a look at the [change log](https://github.com/thelounge/lounge/blob/master/CHANGELOG.md).

Here are the additions made to The Lounge v1.2.0 compared to Shout v0.53.0:

- The Lounge can be proxied behind a `/path/` URL
- `/invite <nick> <channel>` is supported, as well as `/invite <nick>` to invite a user to the current channel
- Action messages (joins, nick changes, ...) are human-readable
- Emitted notices are sent back to the user
- Customizable ability to emit notifications on all messages
- Many bug fixes and performance improvements
- Many minor UI improvements
- Slightly more up-to-date documentation
- Slightly more up-to-date dependencies
- More disclosure with badges for CI and dependency tracking
- There is no need to compile assets when contributing
- All JS and CSS files are automatically linted