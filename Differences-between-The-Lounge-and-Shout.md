If you land on this project after visiting the original project, [Shout](https://github.com/erming/shout), you might be wondering which version to choose, what are the differences between the two projects, is it worth switching, ...

This page only gathers the technical differences between the two projects. It is a summary of the features and improvements added on The Lounge. For a more comprehensive and detailed list, take a look at the [change log](https://github.com/thelounge/lounge/blob/master/CHANGELOG.md).

Here are the additions made to The Lounge v2.3.1 compared to Shout v0.53.0:

- Auto-away when client isn't open
- Massively improved auto-complete for nicknames, colors, channels, commands, and emoji [(gif)](https://user-images.githubusercontent.com/113730/26863276-a565fad8-4b1f-11e7-8aa4-21bb812c2568.gif)
- In-app help center
- Debug settings
- Full-screen thumbnail viewer and support for multiple link embeds per message
- Support of `/away`, `/back`, `/ban`, `/unban`, `/banlist`
- Date separator
- URLs can contain network connection defaults
- Display wallops in server window
- Nick can be changed from the UI
- Menu can be open with a slideout gesture on mobile
- Support of `/list` to list existing channels
- Supports Node v4 and up only
- WEBIRC
- oidentd
- LDAP
- Partial IRCv3 compliance
- Auto-reconnection
- In-channel unread marker
- Custom highlights
- Auto-expanding message input
- Client-side theme selector
- Can limit in-memory chat history size
- Built-in support for HTTP/2
- Users can change their passwords in the settings
- Users can set custom CSS to be applied to the client
- The Lounge can be proxied behind a `/path/` URL
- Public instances can be locked to a single IRC network
- Unknown commands are sent to the IRC server instead of being ignored
- `/invite <nick> <channel>` is supported, as well as `/invite <nick>` to invite a user to the current channel, and a notification gets triggered for them
- Improved `/connect` command
- Action messages (joins, nick changes, ...) are human-readable
- Hostmasks are displayed in `join`/`part`/`quit` messages
- Emitted notices are sent back to the user
- Better notifications and better integration with the browsers
- Customizable ability to emit notifications on all messages
- Favicon changes color with new messages
- Right-click and dropdown context menus
- Nice `whois` information
- Many bug fixes and performance improvements to the app and the CLI
- Many minor UI improvements
- Fully up-to-date dependencies
- Slightly more up-to-date documentation
- Some tests to help discovering regressions over time
- More disclosure with badges for CI and dependency tracking
- There is no need to compile assets when contributing
- All JS and CSS files are automatically linted
