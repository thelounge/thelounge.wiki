As of version 1.3.0 with the addition of [#83](https://github.com/thelounge/lounge/pull/83), The Lounge allows users to add custom CSS rules to customize and tweak some parts of the client dynamically.

This page aims to document a few of the useful tweaks people have come up with so far.

If you end up using a lot of custom CSS (and use The Lounge on multiple devices), you might want to put your rules into a file and include it via custom CSS, so you don't have to enter your rules on every device:
```css
/* assuming your file is in the client/themes directory */
@import url('themes/my-custom-rules.css');
```

1. [Bigger CSS box](#bigger-custom-css-field)
1. [Change the font](#change-the-font)
1. [Hide ident and hostmasks](#hide-ident-and-hostmasks)
1. [Wrap nicks with chevrons](#wrap-nicks-with-chevrons)
1. [Compact sidebar](#compact-sidebar)
1. [No nick indentation](#no-nick-indentation)
1. [Last join/part/quit only](#last-joinpartquit-only)
1. [Hide the sidebar close buttons](#hide-the-sidebar-close-buttons)
1. [Thinner channel sidebar](#thinner-channel-sidebar)
1. [Thinner user list](#thinner-user-list)
1. [Disable styling in messages](#disable-styling-in-messages)
1. [Hide nick in message input](#hide-nick-in-message-input)
1. [Change the color of your own messages](#change-the-color-of-your-own-messages)
1. [Transparent number of messages badge](#transparent-number-of-messages-badge)
1. [Hide unread marker](#hide-unread-marker)
1. [Hide join/part/quit in specific channel only](#hide-joinpartquit-in-specific-channel-only)
1. [Hide messages from specific nick](#hide-messages-based-on-nick)
1. [Change message spacing/density](#change-message-spacingdensity)
1. [Hide link previews in a specific channel](#hide-link-previews-in-a-specific-channel)
1. [Hide link previews for a specific user](#hide-link-previews-for-a-specific-user)
1. [Hide link previews for URLs containing a specific string](#hide-link-previews-for-urls-containing-a-specific-string)
1. [Hide previews by default for a specific user](#hide-link-previews-by-default-for-a-specific-user)
1. [Enlarge images in link previews](#enlarge-images-in-link-previews)
1. [Add Nicknames to IRC Names](#add-nicknames-to-irc-names)
1. [Hide the sidebar logo](#hide-the-sidebar-logo)

### Bigger custom CSS field

```css
#user-specified-css-input {
	height: 400px;
}
```

### Change the font

```css
body {
	font-family: "Comic Sans MS";
}
```

### Hide ident and hostmasks

Removes the `(~ident@irc.example.com)` part from join/part/quit actions.

```css
#chat .hostmask {
	display: none;
}
```

### Wrap nicks with chevrons

This will add &lt; and &gt; around sender's nicks, in the following format:

```
<nick> Hello!
```

```css
.messages .from .user:before {
	opacity: 0.5;
	content: "<";
}
.messages .from .user:after {
	opacity: 0.5;
	content: ">";
}
```

### Compact sidebar

This makes the sidebar compact to display more networks/channels on the screen.

```css
#sidebar .networks {
	padding: 10px 0;
}

#sidebar .network {
	margin-bottom: 10px;
}

#sidebar .chan {
	padding: 5px 15px;
}
```

### No nick indentation

Always displays the chat window in the mobile form. It prevents messages from being aligned to the same column and instead displays messages right by the nick. Turns this:

```
0:00                       <nick> Hello!
0:01  <UserWithAVeryVeryLongNick> Hi
```

into this:

```
0:00  <nick> Hello!
0:01  <UserWithAVeryVeryLongNick> Hi
```

```css
#chat .content {
        padding-left: 0;
}
#chat .messages {
	display: block;
	padding: 5px 10px;
}
#chat .msg:last-child {
	height: auto;
}
#chat .time {
	display: inline;
}
#chat .from,
#chat .text {
	background: none;
	border: 0;
	display: inline;
}
#chat .from::after{
        display:none;
}
#chat .from {
        width: auto;
        padding-left: 5px;
        padding-right: 5px;
}
#chat .wrap {
	display: inline;
}
```

### Last join/part/quit only

This one is a bit strange. It hides all join, part and quit events from the chat log except if it is the last message of the channel. Its use is pretty limited, but it gives the possibility to see those events on big channels without having the window filled with them. Appears to work best on mildly active channels.
```css
/* Only show last join/part/quit messages */
#chat .msg.join,
#chat .msg.part,
#chat .msg.quit {
	display: none;
}
#chat .msg.join:last-child,
#chat .msg.part:last-child,
#chat .msg.quit:last-child {
	display: table-row !important;
}
@media (max-width: 479px) {
	#chat .msg.join:last-child,
	#chat .msg.part:last-child,
	#chat .msg.quit:last-child {
		display: inline;
	}
}
```

### Hide the sidebar close buttons

The <kbd>&times;</kbd> buttons that appear in the channel list on the currently
active channel can sometimes be clicked by accident. This snippet removes it, so
that the only way to leave a channel is by clicking "Leave" in the context menu.

```css
#sidebar button.close {
	display: none;
}
```

### Thinner channel sidebar

A nice addition to the compact sidebar, this also makes it thinner.
```css
#sidebar,
#footer,
.tse-scroll-content {
    width: 150px /*Change this to choose a width, change #main to the same*/
}

#main {
    left: 150px
}

#sidebar div.chan {
    width: 120px /*Change this to roughly 20-30px less than the width*/
}
```

### Thinner user list

```css
#chat .sidebar {
    width: 150px
}
#chat .channel .chat {
    right: 150px
}
```

### Disable styling in messages

This removes all colors, boldness, italics, underline, strikethrough, and
monospace font styles that can be embedded in the messages themselves.

```css
#chat .text > span[class|="irc"] {
	color: inherit;
	background-color: inherit;
	font-weight: inherit;
	font-style: inherit;
	font-family: inherit;
	text-decoration: inherit;
}
```

### Hide nick in message input

```css
#nick {
	display: none;
}
```

### Change the color of your own messages

```css
#chat .self .text {
	color: rebeccapurple;
}
```

### Transparent number of messages badge
```css
#sidebar .badge {
	opacity: 0.8;
}
```

### Hide unread marker

```css
.unread-marker {
	display: none;
}
```

### Hide join/part/quit in specific channel only

Replace #thelounge with channel you want to do this in

```css
#chat .chan[data-title="#thelounge"] .msg.quit,
#chat .chan[data-title="#thelounge"] .msg.part,
#chat .chan[data-title="#thelounge"] .msg.join { display: none; }
```

### Hide messages based on nick

A temporary way to `/ignore` somebody until it is implemented in The Lounge.

```css
#chat .msg[data-from="username"] {
	display: none;
}
```

Note that you will still be notified if this user mentioned your name, and messages from them will still increment the unread message counter.

### Change message spacing/density

This adjusts the vertical gap between messages. `2px` is the default spacing,
lower values will increase the density, higher values will improve readability.

```css
#chat .time,
#chat .from,
#chat .content {
	padding-top: 2px;
	padding-bottom: 2px;
}
```

### Hide link previews in a specific channel

```css
div .chan[data-title="#thelounge"] div.preview { 
	display:none; 
}
```

### Hide link previews for a specific user

This is useful to silence bots that automatically fetch URL previews, already 
being fetched by The Lounge's built-in preview mechanism.

```css
#chat .msg[data-from="MyBot"] div.preview  {
	display: none;
}
```

### Hide link previews for URLs containing a specific string

```css
div.preview[data-url*="github.com"] {
    display:none;
}
```

### Hide link previews by default for a specific user

Doesn't fully disable the preview but hides it by default (even when you have auto show enabled) while still allowing to show it manually.  
This is useful to silence bots that automatically fetch URL previews, already 
being fetched by The Lounge's built-in preview mechanism, while still allowing to view the preview in case it contains more info.

```css
#chat .msg[data-from="Wendy"] .toggle-button {
	transform: rotate(90deg);
}

#chat .msg[data-from="Wendy"] .toggle-button.opened {
	transform: rotate(0deg);
}

#chat .msg[data-from="Wendy"] .toggle-content {
    display: inline-flex !important;
}

#chat .msg[data-from="Wendy"] .toggle-content.show {
    display: none !important;
}
```

### Enlarge images in link previews

```css
#chat .toggle-content .thumb {
        max-width: 200px;
        max-height: 200px;
}
/* larger images mean there's more than one line of space for the descriptive text, so it can wrap */
#chat .toggle-text {
        white-space: initial;
}
```

### Add nicknames to IRC names

```css
span.user[data-name="BadIRCName"]::before {
    content: "(GoodIRCNickname) ";
}
```

### Hide the sidebar logo

```css
#sidebar .logo-container {
	display: none;
}
```