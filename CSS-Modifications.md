As of version 1.3.0 with the addition of [#83](https://github.com/thelounge/lounge/pull/83), The Lounge allows users to add custom CSS rules to customize and tweak some parts of the client dynamically.

This page aims to document a few of the useful tweaks people have come up with so far.

If you end up using a lot of custom CSS (and use The Lounge on multiple devices), you might want to put your rules into a file and include it via custom CSS, so you don't have to enter your rules on every device:
```css
/* assuming your file is in the client/themes directory */
@import url('themes/my-custom-rules.css');
```

1. [Better CSS box](#better-css-box)
1. [Change the font](#change-the-font)
1. [Hide ident and hostmasks](#hide-ident-and-hostmasks)
1. [Display nicks as `<Nick>`](#display-nicks-as-nick)
1. [Compact sidebar](#compact-sidebar)
1. [No nick indent](#no-nick-indent)
1. [Last join/part/quit only](#last-joinpartquit-only)
1. [Hide the sidebar close button](#hide-the-sidebar-close-button)
1. [Thinner channel sidebar](#thinner-channel-sidebar)
1. [Thinner user sidebar](#thinner-user-sidebar)
1. [Disable all colors](#disable-all-colors)
1. [Hide user label](#hide-user-label)
1. [Change self-message color](#change-self-message-color)
1. [Transparent number of messages badge](#transparent-number-of-messages-badge)
1. [Hide unread marker](#hide-unread-marker)
1. [Hide join/part/quit in specific channel only](#hide-joinpartquit-in-specific-channel-only)
1. [Hide all join/part/quit](#hide-all-joinpartquit)
1. [Hide messages from specific nick](#hide-messages-based-on-nick)
1. [Change message spacing/density](#change-message-spacingdensity)
1. [Hide link previews in a specific channel](#hide-link-previews-in-a-specific-channel)
1. [Hide link previews for a specific user](#hide-link-previews-for-a-specific-user)
1. [Hide link previews for URLs containing a specific string](#hide-link-previews-for-urls-containing-a-specific-string)
1. [Enlarge images in link previews](#enlarge-images-in-link-previews)

## Better CSS box
The default is pretty small (assuming people will resize it in their browser). This makes it longer by default and sets it to monospace font for better code display
```css
/* Better CSS box */
#user-specified-css-input {
	font-family: monospace;
	height: 400px;
}
```


## Change the font
```css
/* Change everything's font */
body {
	font-family: "Comic Sans Ms";
}
```


## Hide ident and hostmasks
Removes the `(~ident@irc.example.com)` part from join/part/quit actions, until we redo the settings page to support that option natively.
```css
#chat .hostmask {
	display: none;
}
```


## Display nicks as `<Nick>`

```
0:00 <Nick> Hello!
```

```css
/* <Nick> */
.messages .from .user:before {
	content: "<";
}
.messages .from .user:after {
	content: ">";
}
```


## Compact sidebar
This modification makes the sidebar appear more compact, which helps displaying more channels for people on a lot of networks/channels.
```css
/* Compact sidebar */
#sidebar .networks {
	padding: 6px 2px 6px 30px;
}
#sidebar .network {
	margin-bottom: 10px;
}
#sidebar .chan {
	margin-right: 20px;
	padding: 2px 5px 4px 5px;
	width: auto;
	border-bottom: #3c485c 1px solid;
}
#sidebar .chan:before {
	display: none;
}
#sidebar .chan .badge {
	margin-top: -1px;
	right: 5px !important;
}
#sidebar .chan .close {
	top: 2px; right: -5px;
}
```


## No nick indent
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
/* No nick indent */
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


## Last join/part/quit only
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

## Hide the sidebar close button
Don't you just hate having that close button on the active channel? So do I. Here's how you get rid of it.
```css
.close {
	display:none;
}
```

## Thinner channel sidebar
A nice addition to the compact sidebar, this also makes it thinner.
```css
/*Thinner sidebar*/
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

## Thinner user sidebar
Does the same as thinner channel sidebar, but for the users sidebar.
```css
/*Thinner user sidebar*/
#chat .sidebar {
    width: 150px
}
#chat .channel .chat {
    right: 150px
}
```

## Disable all colors
Doesn't show IRC colors anywhere.

```css
/* No colors */
#chat .irc-fg1,
#chat .irc-fg2,
#chat .irc-fg3,
#chat .irc-fg4,
#chat .irc-fg5,
#chat .irc-fg6,
#chat .irc-fg7,
#chat .irc-fg8,
#chat .irc-fg9,
#chat .irc-fg10,
#chat .irc-fg11,
#chat .irc-fg12,
#chat .irc-fg13,
#chat .irc-fg14,
#chat .irc-fg15,
#chat .irc-bg1,
#chat .irc-bg2,
#chat .irc-bg3,
#chat .irc-bg4,
#chat .irc-bg5,
#chat .irc-bg6,
#chat .irc-bg7,
#chat .irc-bg8,
#chat .irc-bg9,
#chat .irc-bg10,
#chat .irc-bg11,
#chat .irc-bg12,
#chat .irc-bg13,
#chat .irc-bg14,
#chat .irc-bg15 {
	color: inherit !important;
	background: transparent;
}
```

## Hide user label
```css
/* Hide user label in user input */
#nick {
    display: none;
}

#form #input {
    padding-left: 10px !important;
}
```

## Change self-message color
```css
#chat .self .text {
    color: white;
}
```

## Transparent number of messages badge
```css
#sidebar .badge {
    opacity: 0.8;
}
```

## Hide unread marker
```css
.unread-marker {
    display: none;
}
```

## Hide join/part/quit in specific channel only
Replace #thelounge with channel you want to do this in
```css
#chat .chan[data-title="#thelounge"] .msg.quit,
#chat .chan[data-title="#thelounge"] .msg.part,
#chat .chan[data-title="#thelounge"] .msg.join { display: none; }
```

## Hide all join/part/quit
Don't see any more of those pesky join/part/quit messages. Phew.
```css
#chat .condensed-summary{
	display: none !important;
}
```

## Hide messages based on nick
A temporary way to `/ignore` somebody until it's implemented.
```css
#chat .msg[data-from="username"] {
    display: none;
}
```

## Change message spacing/density
Adjusts the vertical gap between messages. Setting the properties below to `1px` will allow you to fit more messages on the screen at once. `2px` is the default setting. Values of `3px` or higher provide extra separation between messages for potentially better readability.
```css
/* Adjust gap between messages */
#chat .time, #chat .from, #chat .content {
	padding-top: 2px;
	padding-bottom: 2px;
}
```

## Hide link previews in a specific channel
```css
div .chan[data-title="#thelounge"] div.preview { 
	display:none; 
}
```

## Hide link previews for a specific user
Useful for bots that fetch URL titles and post them to the channel, repeating the URL or at least the domain
```css
#chat .msg[data-from="Wendy"] div.preview  {
    display:none;
}
```

## Hide link previews for URLs containing a specific string
You can use github.com, like in this example, but also any other part/substring of a URL.
```css
div.preview[data-url*="github.com"] {
    display:none;
}
```

## Enlarge images in link previews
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