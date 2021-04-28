## Intro

I created this mainly (and quickly) with React hooks/functional components, RoomService and NextJS as an alternate viewer with some of my personal user preferences/“fixes” made to interaction (for card selection/link clicking, etc) compared to the original website-hosted app which was done in Elm language at https://gingkoapp.com (version 1 stable) and https://gingkowriter.com/ (Version 2 wip). Key difference is it supports shared room hosted viewing of note cards.

Currently, you can only use this to view published Gingko legacy (stable) v1 documents at the main `gingkoapp.com` domain.

## Usage

### Room sessions

To set up a room, click on the Top right hand corner Bell 🔔 icon while viewing a doc tree via `/{treeid}`, and once the URL in address bar changes to `/room/{roomid}`, you can share the URL in the address bar for others to join a room session. Your selection focus card will cause others within the same session to view the same note card as well.

### Embed feature (no interface)

You can emb the `/{treeid}` viewing URL by appending `?emb` query string at the end of the URL, which can be useful for iframe embed viewing and such as it won't show the accompanying application user GUI and only show the document itself.