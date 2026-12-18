# Reun Browser

[![Reun Browser for Mac](https://reun.dev/assets/social.jpg)](https://reun.dev)

The Mac browser your agent can use. Claude Code and Codex open your tabs, click through them,
read the console and fill forms where you're already signed in, on the plan you already pay for.
And it's a complete everyday browser around that: Arc-style Spaces, Split View, Peek, ad blocking,
passwords, passkeys and iCloud Sync.

[Download for Mac](https://reun.dev/download/arm64) · [Intel Mac](https://reun.dev/download/x64) ·
[All features](https://reun.dev/features) · [Switch from Arc](https://reun.dev/switch-from-arc)

## What your agent can do

| | |
|---|---|
| Chat beside the page | ⌘E opens Claude Code or Codex next to the page. It reads the page and acts on it. Reun adds no AI fee or API markup |
| Terminal agents | Reun installs a reun command and a skill for Claude Code and Codex, so the agent in your terminal works in your browser. No MCP server to set up |
| About 60 browser tools | Open and read pages, take snapshots, click and type, upload files, read console messages and network requests, take screenshots, save PDFs |
| Your signed-in tabs | The agent works where you're already signed in. When a site asks for a password, Reun fills the saved one, so it never reaches the model |
| Notes for your agent | ⌥⌘A freezes the window. Click what's wrong, write what you want, and the agent gets a numbered screenshot. Tell it "I left notes" |
| Watch a page | A chat checks a page every 15 minutes to 7 days while Reun is open and notifies you when something changes |
| Mods in a sentence | "Hide Shorts on YouTube." The agent writes a Mod for the site, and it applies on every visit |
| Canvas and Projects | Put live pages, chats and notes on one board. Write a Project's instructions once and every chat in it starts with them |
| You stay in charge | By default the agent asks before page scripts, Mods, uploads or closing your tabs. Settings, passwords and approvals are off-limits to it |

### Try it

In your terminal agent:

> Signup fails for new accounts on localhost:3000. Reproduce it in Reun, find the request that
> fails and fix the handler. Then go through signup again.

> I left notes in the browser. Fix them all and show me a screenshot of the page when you're done.

Beside a page (⌘E):

> Check this permit every six hours. Let me know if the status changes or I need to do anything.

## Everything else a browser needs

| | |
|---|---|
| Tabs and Spaces | Vertical sidebar with Favorites, pinned tabs and nested folders, Today with auto-archive. Spaces with their own colour and icon (⌃1–9), each on its own browser account if you like |
| Browsing | Split View with up to four pages, Peek (⇧-click), a little window for links from other apps, ⌘L command bar, ⌃Tab recent-tab switcher |
| Passwords and passkeys | Save and fill, Use Strong Password, Touch ID, separate logins per account. iCloud Keychain passkeys are coming in December |
| Payment cards | Save and fill at checkout, Touch ID for every fill, never synced |
| Sync | iCloud Sync between your Macs, end-to-end encrypted with a code. No Reun account |
| Extensions and blocking | Chrome Web Store extensions, separate per account. Built-in ad and tracker blocking with uBlock Origin's filters and EasyList |
| Streaming | Widevine built in: Netflix, Spotify and other protected streams play |
| Translation | Translate Page with Apple Translation, right on your Mac (macOS 15+) |

## Moving from Arc

Arc stops working on December 22, 2026. Reun reads Arc's files on your Mac and brings over your
Spaces, Favorites, pinned tabs, folders, Today tabs and split views, with cookies and saved
passwords, in one import. Arc already deleted? Its Data Export file still brings back Spaces and
folders. Dia and Chrome import too. [How it works](https://reun.dev/switch-from-arc)

## Install

Download the DMG above and drag Reun to Applications. It is signed with an Apple Developer ID
and notarized by Apple. Or in Terminal:

    curl -fsSL https://github.com/reunbozdo/reun-browser/releases/latest/download/install.sh | sh

macOS 13 or later, Apple Silicon or Intel. For the agent, sign in with an account that includes
Claude Code or Codex. Browsing works without one.

## This repository

It holds the signed builds, and the browser updates itself from them. Report a problem from the
browser (Support → Report a problem) or write to support@reun.dev.
[Privacy](https://reun.dev/privacy)
