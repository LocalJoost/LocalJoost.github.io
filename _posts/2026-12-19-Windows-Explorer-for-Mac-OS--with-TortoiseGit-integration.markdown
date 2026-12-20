---
layout: post
title: Windows Explorer for Mac OS - with TortoiseGit integration
date: 2026-12-19T00:00:00.0000000+01:00
categories: []
tags:
- MacOS
- File Explorer
published: true
permalink: 
featuredImageUrl: https://LocalJoost.github.io/assets/2026-12-19-Windows-Explorer-for-Mac-OS--with-TortoiseGit-integration/WinMacExplorer.png
comment_issue_id: 505
---
## Let's start with a nice rant

I am not sure if this is the most off-topic blog post I have ever written, but it must come close. In my line of work, I sometimes need to use a Mac. My employer issued me a Mac Mini M4, which I use for various purposes. Maybe I am just old, conservative, or simply set in my ways, but I really dislike the OS. Don't get me wrong, the hardware is awesome. It's unbelievable how much power that little silent box packs, even with only 16GB of RAM and half a TB of storage. But the OS - don't get me started. The childish 'genie' animations, the illogical and unclear way to manipulate windows, with the window buttons on the left and the scroll bar on the right - as far apart as they can possibly be - the reverse scrolling, the weird way the dock works (I never understand why it is split in two parts), the distracting jumping icons that drive me into a rage, the menu bar that always sits on top of the screen in stead on the window, the extremely restricting security that requires you to fill in your password for almost everything (you think Vista UAC was bad?), but most of all - the *Finder*. I wonder if, in the history of software development, there has ever been anything whose name was so ironically *wrong* because I can never find *anything* using that abysmal piece of crap and it never, ever gives me any inkling of where on the bloody disk I actually am. I guess because Apple thinks you don't need to know.

## Welcome to the wonderful world of Vibe Coding

Yesterday, when a community member asked for volunteers to test something on various Macs, I offered mine. I struggled with the Finder again trying to find where downloads went, and we agreed the Windows 11 File Explorer, which certainly has flaws of its own, is still a whole lot better than Finder. I responded that I wished someone would port that File Explorer to macOS, preferably with a TortoiseGit-like integration, so I could just use that instead in stead of the jarring Finder experience. And I stopped right there. I realized - why don't I do that *myself*?

This afternoon, I installed Claude Code on the Mac, fired it up and described what I wanted; it installed the necessary tools and after about an hour of back and forth with my friend Claude, I had this:

![MacWinExplorer](/assets/2026-12-19-Windows-Explorer-for-Mac-OS--with-TortoiseGit-integration/WinMacExplorer.png)

I *really* LOL'd at the "This PC" entry. That should have been "This Mac", but I instructed the result should act as Explorer as much as possible, and Claude followed my instructions to the letter so it would be fitting to leave it in.

## What it is

In a nutshell: Explorer for Mac is a native macOS app that looks and behaves as much as possible like the Windows 11 File Explorer, with Git integration that works like TortoiseGit. It is not a web app wrapped in a browser, not Electron, and not a theme on top of Finder - it is plain Swift and AppKit, so it starts fast and stays fast. I specifically asked for all the good things about File Explorer, but not its bugs and not its occasional urge to think for half a minute before showing the contents of a folder. 

## What it can do

### It looks like Explorer

- **Tabs.** In the title bar, where they belong. Ctrl+T, Ctrl+W and Ctrl+Tab do what you expect.
- **Minimise, maximise and close buttons on the right.** If you insist on the red-yellow-green traffic lights on the left, there is an option for that in the View menu. I added it out of politeness; I don't use it.
- **A breadcrumb address bar.** Click on it and you can type a path. Type `cmd`, `terminal` or `code` and it opens a terminal or VS Code in the current folder, because muscle memory is a thing.
- **The command bar.** New, Cut, Copy, Paste, Rename, Share, Delete, Sort, View, Filter and the obligatory "..." menu. All the usual suspects.
- **The navigation pane.** Quick access with pinned folders, This PC with your drives (complete with the little fill-level bars), and a Home page showing recent files.
- **All the views.** Extra large, large, medium and small icons, List, Details and Tiles - Ctrl+Shift+1 to 7, just like on Windows.
- **Preview and Details panes.** Alt+P and Alt+Shift+P. Quick Look does the heavy lifting behind the scenes, so it previews pretty much anything your Mac can preview.
- **A Properties dialog.** Alt+Enter. Size, contents, dates, the works.

![properties](/assets/2026-12-19-Windows-Explorer-for-Mac-OS--with-TortoiseGit-integration/properties.png)

### It behaves like Explorer

This is where Finder really annoys me, so this is where I was most demanding.

- **Ctrl works.** Ctrl+C, Ctrl+V, Ctrl+X, Ctrl+Z - Ctrl and Cmd both work, so your Windows fingers and your Mac fingers can peacefully coexist.
- **The function keys work.** F2 renames, F5 refreshes, F3 and Ctrl+E search, F4, Alt+D and Ctrl+L go to the address bar.
- **Backspace goes back.** Like it has done since roughly the Jurassic period. Alt+Left, Alt+Right and Alt+Up work as well.
- **Delete deletes.** To the Trash, that is. Shift+Delete deletes permanently, after asking you if you are really, really sure.
- **Copying into a folder that already has that file** gives you the familiar Replace / Skip / Keep both choice, and copies end up named "file - Copy". Yes, really.
- **Undo works for file operations.** Moved a folder to the wrong place? Ctrl+Z.
- **Ctrl+Shift+C copies the path** of the selected item. Ctrl+Shift+N makes a new folder. Wildcards work in the search box.

### It has TortoiseGit built in

This is the part I really wanted, and the reason this is not just a cosmetic exercise.

- **Overlay icons.** Green check for unchanged, red exclamation mark for modified, plus added, deleted, conflicted, unversioned and ignored. Folders show the status of what is in them, and they update live when files change on disk.
- **The context menu.** Right-click and you get Git Sync, Git Commit -> "main" and the TortoiseGit submenu with Pull, Fetch, Push, Diff, Show log, Check for modifications, Stash, Resolve, Revert, Clean up, Switch/Checkout, Merge, Create Branch/Tag, Blame and Add to ignore list. Outside a repo you get Git Clone and Create repository here.
- **The windows.** A commit dialog with a file list and check boxes, a log viewer with a proper branch graph, a side-by-side diff viewer and a blame viewer. If you have used TortoiseGit, you will feel right at home - which was precisely the point.
- **A progress window that shows what git is actually doing**, instead of a Spinner and the hope something is happening indeed.

![tortoisegit](/assets/2026-12-19-Windows-Explorer-for-Mac-OS--with-TortoiseGit-integration/tortoisegit.png)

![logwindow](/assets/2026-12-19-Windows-Explorer-for-Mac-OS--with-TortoiseGit-integration/logwindow.png)

### Signing in with your browser

The first time I tried to clone one of my repos, it asked for my GitHub password. As everyone knows, GitHub has not accepted passwords for Git operations since 2021, so that prompt was completely useless. On Windows, Git Credential Manager handles this - it simply opens a browser and you sign in. On a Mac you usually have to install that yourself, and you don't know that until things fail.

After some, let's say, *robust feedback* from my side, Explorer now notices when you are about to talk to GitHub, GitLab, Bitbucket or Azure DevOps without Git Credential Manager installed. It then offers to download Microsoft's signed installer and installs it for you. MacOS asks for your password once, your browser opens, you sign in, and the clone just continues. 

## Getting it

The code is on [GitHub](https://github.com/LocalJoost/MacWinExplorer) under the MIT license. If you just want to use it, grab the zip from the [releases page](https://github.com/LocalJoost/MacWinExplorer/releases), unzip it and drag Explorer to your Applications folder. It needs macOS 14 or later and runs on both Apple Silicon and Intel Macs.

One caveat: the app is not notarized by Apple, because I am not going to pay Apple a yearly fee for the privilege of giving away a free tool. Also, I am not quite sure if the gods of the Cupertino Olympus would be amused enough to allow it into the Mac App Store, even if I tried. So the first time you start it, macOS will tell you it cannot verify the app. Click Done, go to System Settings > Privacy & Security, scroll down (all the way down) till you see the blocked Explorer app and click "Open Anyway". You only have to do this once - after that, macOS grudgingly accepts that you know what you are doing.

## Conclusion

Was I involved in writing the code? Nope. I described what I wanted, complained when something was wrong, and Claude Code (running Claude Opus 5.5) did the rest. Getting from the first prompt to a single clean commit took about an hour. I have logged - and wasted - more time struggling with the Finder over the years than it took to make this. Or rather, to have it made.

For years, most blog posts here were about something I made - or at least something I made with considerable help from a coding assistant. This time I made nothing. I don't even *know* how to write code in Swift. I described an app, told an AI that what it made was wrong a few times (sometimes not very politely), and an hour later there was a Windows Explorer for the Mac that is in some ways better than the original. It's certainly faster.

Do I find that slightly unsettling? Yes. Am I going to use it every time I have to work on a Mac? Also yes. That is the way of the world.

Credit goes to Anthropic's Claude for writing literally all of it. I hope it is useful for all of you who, like me, are occasionally forced to use a Mac and find Finder - let's say - an acquired taste. It has an MIT license for a reason - it seems to work, it works for *me*, but YMMV. I did not do a code review because I haven't got the foggiest idea about Swift code conventions.

## P.S. 

Finally: dear Mac fans, you are not the target audience of this blog post. I know macOS works for you and it's the best thing ever. However, if you are annoyed by my assessement of macOS and feel the urge to show me the error of my ways, for the sake of efficiency please assume I am a misguided old conservative Windows user who is beyond conversion, redemption or salvation - and leave me in my own ignorant little world ;).  That saves us both frustration and possibly a flame war. In the mean time, I just want to get work done, I have found a way to fix (or bypass) the part that most undermined my productivity when I use a Mac.