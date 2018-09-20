Welcome to the maintainers' corner of The Lounge.<br>
This page provides our contributors with a broad overview of how we operate, and our project maintainers with a ground set of rules and recommendations to follow.

1. [Maintainers and responsibilities](#maintainers-and-responsibilities)
1. [Review process](#review-process)
1. [Test a PR locally](#test-a-pr-locally)
1. [Labels](#labels)
1. [IRC channel](#irc-channel)
    1. [Manage privileges](#manage-privileges)
1. [Releasing The Lounge](#releasing-the-lounge)

## Maintainers and responsibilities

The primary duty of a project maintainer is to review opened PRs ([process detailed below](#review-process)), and assess open issues by providing content and/or approval/refusal to an issue author, assessing duplicates or invalid issues, ...

People listed below are the project maintainers of The Lounge, along with a few areas of the project that they responsible for. They should not limit their reviews to these areas only, but should be pinged whenever another reviewer acts on a ticket related to them.

- **[@astorije](https://github.com/astorije)**: UX, (future) package system, overall overview of the entire project, releases
- **[@maxpoulin64](https://github.com/maxpoulin64)** (`Max-P` on the IRC channel): Performance, bugs
- **[@xPaw](https://github.com/xPaw)**: IRC core
- **[@YaManicKill](https://github.com/YaManicKill)**: (future) package system, overall overview of the entire project

Maintainers should also keep an eye on Shout's [commit history](https://github.com/erming/shout/commits/master) and [recently closed PRs](https://github.com/erming/shout/pulls?q=is%3Apr+is%3Aclosed+sort%3Aupdated-desc), and open PRs with cherry-picked changes when necessary.

Additionally, the following folks are not core maintainers, but help with other projects of the organization:

- **[@MaxLeiter](https://github.com/MaxLeiter)** is in charge of maintaining the [repository for the `lounge-bot`](https://github.com/thelounge/lounge-bot) as well as the [demo](http://avatar.playat.ch:1000/).
- **[@williamboman](https://github.com/williamboman)** (`Impaloo` on the IRC channel) oversees the [Docker container](https://github.com/thelounge/docker-lounge).

## Review process

Each PR must be reviewed and approved by 2 project maintainers minimum using GitHub reviews ("Review changes" button).

When the change is non-trivial, and in addition to the two reviews, the reviewers should leave extra few days before merging, to make sure other project maintainers can step in if they have concerns.

If the PR comes from a project maintainer **and** is only made of a minor change, only one review from another reviewer is required. If the change is more involved, the 2-review process applies.

There are a few exceptions that can lead a project maintainer to merge a PR as-is, without any review:
- A PR opened using the "Revert" button on GitHub, after an earlier PR broke the `master` branch. **No other changes to the original PR may be merged without reviews.**
- When making a release, the commit containing the change log entry, the commit containing the version bump, and the tag for this version bump are made directly to the `master` branch. See the [release section](#release-the-lounge) for more details about this.

Project maintainers may also give a :-1: if they have very strong concerns about a PR. Note that a :-1:s are a very drastic measure and thus should be used very sparingly and provided with a thorough explanation and details, either on the PR and/or the IRC channel.

## Test a PR locally

Assuming you do not have something already running on port 9000, it's as easy as running the following:

```sh
./scripts/run-pr.sh <ID> # Replace <ID> with the actual PR ID
```

Do not forget to switch back to the `master` branch afterwards.

More details on the [GitHub Help](https://help.github.com/articles/checking-out-pull-requests-locally/) and [the `run-pr.sh` script](https://github.com/thelounge/thelounge/blob/master/scripts/run-pr.sh).

## Labels

When someone opens an [issue](https://github.com/thelounge/lounge/issues) or send us
a [PR](https://github.com/thelounge/lounge/pulls), it should be given the right set of labels.

Most of them will either be given `bug` or `enhancement` and but here are more details about all of them:

- `bug`: Issues that report and PRs that solve any defects that cause
  unexpected behaviors.
- `documentation`: Tickets that mention a lack of documentation, suggest their
  improvement, or PRs that address these.
- `duplicate`: Tickets already solved in the past or already open. Such
  tickets should always link to the previous one on the subject.
- `enhancement`: Tickets that describe a desired feature or PRs that add them
  to the project.
- `help wanted`: Tickets that we would like the community to help us with, by
  either answering questions or send us PRs.
- `invalid`: Issues that appear to not be a bug with the project itself.
- `priority`: Tickets that the core team deemed critical and PRs that the core
  team should look at before others.
- `question`: Tickets that are actually support cases.
- `security`: Tickets that describe a security concern or PRs that must be
  reviewed with extra care regarding security.
- `wontfix`: Tickets that, after discussion and explanation, will not be fixed
  or implemented.

## IRC channel

The official IRC channel of the project is `#thelounge` and is registered to us.

### Manage privileges

To know who has what privileges on the channel, run:

```
/msg ChanServ flags #thelounge
```

Existing project maintainers are given `op` status (not automatically) and are automatically voiced.

When a new project maintainer joins the organization, ask them to be registered and identified with NickServ, then run:

```
/msg ChanServ flags #thelounge <nickname> +oV
```

The counterpart when they leave is simply:

```
/msg ChanServ flags #thelounge <nickname> -oV
```

## Releasing The Lounge

1. Find out what part of the version number to increment (`major`, `minor` or `patch`) by reading the [Semantic Versioning document](http://semver.org/).

1. In a terminal, make sure you are on `master` and completely up-to-date with the remote server. To be safe, install dependencies (`yarn install`) and run tests/linting locally (`yarn test`).

1. Update the [CHANGELOG.md](https://github.com/thelounge/lounge/blob/master/CHANGELOG.md) file using the generator: `node scripts/changelog (major|minor|patch|vX.Y.Z-(pre|rc).N)`
    1. If this is a stable release, you will have to spend a lot of time curating the file before committing it.
    1. If this is a pre-release / RC, simply run the `git commit` command prompted.

1. Bump the version in the `package.json` file, commit it, and create a tag for it, using: `npm version (major|minor|patch|vX.Y.Z-pre.N)`

1. Push both commits and the tag to GitHub: `git push --follow-tags`
  **Do not use `git push --tags`.**

1. Go to the [release list](https://github.com/thelounge/lounge/releases), click on the new tag, then on "Edit tag", and copy/paste the change log entry to the new release title and description, optionally mark it as a pre-release.

1. After pushing the tag, Travis CI will build and, if successful, publish it to the [npm package](https://www.npmjs.com/package/thelounge). It will also set the correct [npm distribution tag](https://docs.npmjs.com/cli/dist-tag).

1. In `#thelounge` on Freenode, update the version number in channel topic using `/cs topic #thelounge <topic>`

1. In the [Debian/Ubuntu package repository](https://github.com/thelounge/thelounge-deb):
    1. Update [the corresponding `version` field](https://github.com/thelounge/thelounge-deb/blob/master/debian/control#L2)
    1. [Create a tag](https://github.com/thelounge/thelounge-deb/releases/new) with a name and title matching the full version (e.g. `v1.2.3-rc.4`).
    1. Travis CI will build and, if successful, upload a `.deb` file to both releases made in both repositories.

Don't forget to thank the PR authors in a commit comment!