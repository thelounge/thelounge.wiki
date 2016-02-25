Welcome to the maintainers' corner of The Lounge.<br>
This page provides our contributors with a broad overview of how we operate, and our project maintainers with a ground set of rules and recommendations to follow.

1. [Maintainers and responsibilities](#maintainers-and-responsibilities)
1. [Review process](#review-process)
1. [Test a PR locally](#test-a-pr-locally)
1. [Labels](#labels)
1. [IRC channel](#irc-channel)
  1. [Manage privileges](#manage-privileges)
  1. [Change the topic](#change-the-topic)
  1. [Set up the GitHub bot](#set-up-the-github-bot)
1. [Release The Lounge](#release-the-lounge)
1. [Protected Branches](#protected-branches)

## Maintainers and responsibilities

The primary duty of a project maintainer is to review opened PRs ([process detailed below](#review-process)), and assess open issues by providing content and/or approval/refusal to an issue author, assessing duplicates or invalid issues, ...

People listed below are the project maintainers of The Lounge, along with a few areas of the project that they responsible for. They should not limit their reviews to these areas only, but should be pinged whenever another reviewer acts on a ticket related to them.

- **[@astorije](https://github.com/astorije)**: UX, (future) package system, overall overview of the entire project, releases
- **[@JocelynDelalande](https://github.com/JocelynDelalande)** (`JocelynD` on the IRC channel): Documentation, privacy, security
- **[@maxpoulin64](https://github.com/maxpoulin64)** (`Max-P` on the IRC channel): Performance, bugs
- **[@xPaw](https://github.com/xPaw)**: IRC core
- **[@YaManicKill](https://github.com/YaManicKill)**: (future) package system, overall overview of the entire project

Maintainers should also keep an eye on Shout's [commit history](https://github.com/erming/shout/commits/master) and [recently closed PRs](https://github.com/erming/shout/pulls?q=is%3Apr+is%3Aclosed+sort%3Aupdated-desc), and open PRs with cherry-picked changes when necessary.

Additionally, **[@MaxLeiter](https://github.com/MaxLeiter)** (`Giraffe_` on the IRC channel) is in charge of maintaining the [repository for the `lounge-bot`](https://github.com/thelounge/lounge-bot) as well as the [demo](http://avatar.playat.ch:1000/).

## Review process

Each PR must be reviewed and approved by 2 project maintainers minimum. Approving a PR means giving a :+1: in a comment.

Here is the typical review process:

1. Alice sees an unreviewed PR, so she decides to give it a shot.
2. She opens it, self-assigns herself to the PR, and sets the proper label(s).
3. She gives a thorough review, tests locally and comments wherever something needs to be changed by the author.
4. When she is happy with the PR, she gives her :+1: and assigns the `second review needed` label.
5. Later, Bob stops by and looks at the [list of PRs already reviewed once](https://github.com/thelounge/lounge/pulls?q=is%3Aopen+is%3Apr+label%3A%22second+review+needed%22).
6. He decides to open the PR Alice reviewed earlier, and potentially makes additional comments.
7. When Bob is happy with the PR, he gives his :+1: and, unless Alice has withdrawn her approval, he merges the PR and removes the `second review needed` label.

For this process to work, there must be sufficient reviewers regularly stopping by the [list of PRs already reviewed once](https://github.com/thelounge/lounge/pulls?q=is%3Aopen+is%3Apr+label%3A%22second+review+needed%22). In fact, this should be the first thing they look at when they spend some time on the project.

When the change is non-trivial, and in addition to the two reviews, the reviewers should leave extra few days before merging, to make sure other project maintainers can step in if they have concerns.

If the PR comes from a project maintainer **and** is only made of a minor change, only one extra :+1: from another reviewer is required. If the change is more involved, the 2-:+1: process applies.

There are a few exceptions that can lead a project maintainer to merge a PR as-is, without any review:
- A PR opened using the "Revert" button on GitHub, after an earlier PR broke the `master` branch. **No other changes to the original PR may be merged without reviews.**
- A PR was given all required :+1:s but the project maintainer wants to reword commit messages before merging. The reworded commits should be in a new PR for tracking purposes. **No other changes to the original PR may be merged without reviews.**
- When making a release, the commit containing the change log entry, the commit containing the version bump, and the tag for this version bump are made directly to the `master` branch. See the [release section](#release-the-lounge) for more details about this.

Project maintainers may also give a :-1: if they have very strong concerns about a PR. Note that a :-1:s are a very drastic measure and thus should be used very sparingly and provided with a thorough explanation and details, either on the PR and/or the IRC channel.

## Test a PR locally

Assuming you do not have something already running on port 9000, it's as easy as running the following:

```sh
git fetch origin pull/ID/head # Replace ID with the actual PR ID
git checkout FETCH_HEAD
npm install && npm test
npm start
```

Do not forget to switch back to the `master` branch afterwards.

More details on the [GitHub Help](https://help.github.com/articles/checking-out-pull-requests-locally/).

## Labels

When someone opens an [issue](https://github.com/thelounge/lounge/issues) or send us
a [PR](https://github.com/thelounge/lounge/pulls), it should be given the right set of labels.

Most of them will either be given `bug` or `enhancement` and, later, `second review needed`, but here are more details about all of them:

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
- `second review needed`: A first reviewer gave his :+1: but now expects a
  second reviewer to step in before this PR can be merged.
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

### Change the topic

```
/msg ChanServ op <own-nickname>
/topic New topic
/msg ChanServ deop <own-nickname>
```

### Set up the GitHub bot

It must be set as a webhook on the web interface, for each repository of the organization.<br>
Before anything, this has been run on the channel:

```
/msg ChanServ set #thelounge mlock -nc
```

Here are the parameters to set (unspecified values must be left blank or unchecked):

> Server: **chat.freenode.net**<br>
> Room: **#thelounge**<br>
> Nick: **GitHub-TheLounge**<br>
> Message without join: **yes**<br>
> Active: **yes**

For management purposes, here are the repositories where the bot has been enabled:

- [x] [thelounge/lounge](https://github.com/thelounge/lounge)
- [x] [thelounge/lounge-bot](https://github.com/thelounge/lounge-bot)
- [x] [thelounge/thelounge.github.io](https://github.com/thelounge/thelounge.github.io)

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

For management purposes, here are the repositories where protecting `master` has been enabled:

- [x] [thelounge/lounge](https://github.com/thelounge/lounge)
- [x] [thelounge/lounge-bot](https://github.com/thelounge/lounge-bot)
- [x] [thelounge/thelounge.github.io](https://github.com/thelounge/thelounge.github.io)
