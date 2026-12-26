# Version history

Every version stays on the [Releases page](https://github.com/Backwatcher/backmarks-windows/releases). Newest first.

## 0.34.4

- New: folders inside topics. Right-click a topic (Food & Recipes, Travel...) › New folder inside. Drag bookmarks and folders into it. Renaming one of your own topics takes its folders along.
- New: Archive. Right-click a bookmark › Move to Archive, for links you're done with but want to keep. Sort leaves them there, and moving a link to Archive never makes a rule.
- New: Send to browsers shows what goes in before anything is written: for each browser, how many bookmarks and folders, and what's left out.
- New: Also send dupes (a tick in that window, remembered). Each dupe goes into a "Duplicates" folder inside the folder its original is in. Dupes whose folder isn't known stay out.

## 0.34.3

- Importing two or more browsers together with Merge no longer lists a folder once per browser. Libraries already saved that way are cleaned when Backmarks opens. Your bookmarks were never affected.
- After a wrong folder password, the password box keeps the cursor, so you can type again right away.
- When Send feedback can't send a message, it now shows what the mail service said, not only "check your internet".

## 0.34.2

- Send feedback now goes to the Backmarks support address, the same one as on the website and in your serial email.

## 0.34.1

- New: Send feedback. A yellow button at the bottom of the left list opens a box for your email and a message (questions, ideas, something that doesn't work). Click Send and it reaches us; we answer by email. Only your email, your message and the Backmarks version are sent, never your bookmarks or history.

## 0.34.0

- New: See an old copy. A dead or probably gone link has a button that opens the page at the Internet Archive, as close as possible to the day you saved it. Also in the right-click menu.
- New: dupes remember their folder. The line under each one says where it was, and a right-click puts it back there.
- New: a forgotten bookmark each day, at the top of All bookmarks. Never from a locked folder. Off in Settings if you don't want it.
- New: tracking tags. Bookmark health shows links with tags like utm_source or fbclid, with examples, and takes them off when you say so. The original link is kept: right-click › Put the original link back.
- New: search looks inside the pages you saved offline too, and shows the sentence where the words were found.
- New: Clean up names (in Suggestions). Suggests better names for ones with a number in front, the website's name at the end, or a link as the name. You see old and new side by side and untick what should stay. Put the old name back any time.
- New: drop a bookmarks file into the window to import it.
- New: right-click Backmarks in the taskbar for Quick find, Import bookmarks and Favorites.
- New: an icon by the clock, if you turn it on in Settings. Click it for Quick find. Backmarks can also keep running there when you close the window; your locked folders lock again.

## 0.33.4

- New: Reader Mode. Read a page you saved offline as clean text with its pictures, without ads or menus, also with no internet. Right-click › Read in Reader Mode.
- New: Watch Later. One list for the videos you saved: add them with a right-click and mark them as watched.
- New: Probably gone. Check links now also finds pages that say "not found" or "no longer available", articles that open the front page now, and websites for sale. You look and decide; they're never called dead.
- New: when you have locked folders, Send to browsers asks: send them as normal folders, or keep them only in Backmarks.
- New: if you turn it on in Settings (off at the start), a link that may be NSFW is checked on its website in the background (only the top of the page, never pictures) and filed in Restricted. Security programs like Malwarebytes may warn about these visits; Backmarks says so first.
- NSFW links find the right Restricted subfolder more often: plurals, words run together in an address, what the page says about itself, and subfolders at any depth all count.
- New in Your Story: What you save, by website. A glowing 3D chart: one ridge per website (the 100 busiest), time from left to right, height and color = how many (red many, blue few). Four boxes on top, the 5 highest peaks named, the busiest spots pulse. Saved counts your bookmarks by the time they were added; Visited counts the pages you opened.
- Every bookmark shows the time it was added, in orange, after the browser name under its name (the date stays on the right). No time when the browser only gave a day. Settings › Time: like this computer, 12-hour or 24-hour, for every time in Backmarks.
- Saved copies now keep the article's pictures too.
- The app now says clearly that a lock works only in Backmarks, not in your browser.
- Lists always stop on whole rows: the top one is no longer half hidden under the heading.
- Import from a file: also reads Firefox's own backup and files saved by older programs. Anything else gets a clear message.
- Fixed: when your internet hiccups, a working website is no longer called dead.
- Fixed: a settings file that can't be read is kept aside, so your serial, passwords and rules are never lost. If Windows stops in the middle of a save, the newest library opens.
- Fixed: one damaged backup no longer hides the others.
- Quick find: the arrow keys keep the chosen line in view.
- Searching is faster, and the page says when there are more than 500 visits.
- Folders and words in any alphabet are compared and sorted correctly.
- A new folder can't get the name of one you already have, and a deleted folder's password goes with it.
- Firefox folders come in the order Firefox shows them.
- Sharing: spreadsheets open with the right letters in Excel, and links in a PDF keep every letter.
- Saved copies: web pages only, no videos or PDF files.
- Windows with many choices scroll when your screen is small.
- In a small window, the search box keeps its room and every button stays readable.
- Fixed: Ctrl+K and Ctrl+Z work right away after a window closes.
- Sort knows many more adult websites, and learns from the ones you keep in Restricted: their unsorted links go there too.
- Sort puts links waiting in a topic into the website's own folder, when you have one.
- Fixed: after Undo, Sort and Suggestions skipped the bookmark you had moved.
- Fixed: the blue message shows at once, never waiting behind an older one.
- Fixed: adding a bookmark you already have tells you where it is, instead of making a second copy.
- Fixed: a folder can't be renamed to a name that's already taken by a topic or a page.
- Fixed: a reminder for "Next month" on the 31st no longer lands a month too late.
- A file without bookmarks, and an empty folder, now get a clear message.
- A double click opens a link or a window only once.
- Looks: the top bar keeps one color while you scroll, and warnings are easy to read in light mode.

## 0.33.3

- Drag a link into the right folder and Backmarks makes a rule by itself: links like it follow, now and later. Settings shows the rules.
- New Sort button at the top: sorts everything again whenever you want. Every folder has its own Sort this folder button too. You see what would move first, and Undo takes it back.
- Warns about links that may be harmful, whose website is gone, or that have an unusual address. On or off in Settings. Your bookmarks are never uploaded.
- Right-click a bookmark, a visit, a website in Visit often or a search to delete it everywhere, its history too.
- Every history row shows the date and the time. Visit often shows your last visit.
- Fixed: scrolling far down in a long history could freeze the app. Saving is faster too.
- Fixed: pages of browser add-ons no longer show up in Visit often.
- Sort learns only from the folders you made and filled yourself.
- Opens faster, and the window keeps answering while Backmarks looks through a big library.
- Fixed: a deleted folder could come back at the next sort because a rule still pointed to it.
- Fixed: folders on the Bookmarks bar were left out of Export and Send to browsers when no loose bookmark was on the bar.
- Fixed: a very old search address could stop the library from showing. A web page that never ends could keep the link check waiting.
- Undo after a delete also keeps the saved offline copy. Restoring a backup keeps folders locked.
- Deleting a locked folder asks for its password.
- Links stuck in Unsorted are sorted when their website or topic already has a folder.
- Tidy folders: Backmarks looks through all your folders when it opens and after an import. Numbered copies like "Garden (1)" go back into "Garden" by themselves.
- When two folders look alike, it compares what's inside and asks you: merge, rename and merge, delete, or leave them.
- You choose which of the two folders stays.
- Imported bookmarks are sorted into your real folders, also from a file. Imported, right under All bookmarks, now simply lists what came from which browser.
- Removes empty folders that only repeat a name, if you say so.
- Fixed: with more than one locked folder, sorting could put adult links in the wrong one. They only go to Restricted now, also from a file you import.

## 0.32.4

- The Buy button opens the page for Backmarks for Windows.

## 0.32.3

**The first Backmarks for Windows**
- Backmarks for Windows 10 and Windows 11 (64-bit).
- Import bookmarks and history from your browsers, or bookmarks from a file (HTML, Pocket, Raindrop, Pinboard).
- Send to browsers: put them in a Backmarks folder, add only what's missing, or replace everything.
- Export bookmarks: your organized bookmarks in one file, on a USB stick or anywhere you choose.
- Your Story goes back up to 30 years: any year, month, day or dates you pick.
- Open a locked folder with Windows Hello.
- Updates itself.

**Good to know**
- Tested most with Chrome. Edge, Firefox, Brave, Opera and Vivaldi are new on Windows: please tell us how it goes.
- Replace everything in Chrome and Put back in Chrome aren't ready for Chrome profiles with Google's older kind of sync. Backmarks tells you and changes nothing.
- Windows may show "Windows protected your PC": click More info, then Run anyway.
