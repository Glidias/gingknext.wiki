## Intro

I created this mainly (and quickly) to try out React hooks , RoomService and NextJS. Development of this will change over time as of now this is only a Proof of Concept. 

## Usage

### Room sessions

To set up a room, click on the Top right hand corner Bell 🔔 icon while viewing a doc tree via `/{treeid}`, and once the URL in address bar changes to `/room/{roomid}`, you can share the URL in the address bar for others to join a room session.

### Embed feature (no interface)

You can emb the `/{treeid}` viewing URL by appending `?emb` query string at the end of the URL, which can be useful for iframe embed viewing and such as it won't show the accompanying application user GUI and only show the document itself.

### Opening local hosted JSON files

You can host/run local JSON files at the [/public/templates/](https://github.com/Glidias/gingknext/tree/master/public/templates) folder by using a treeid that is prefixed with a `-` followed by the filename itself. (ie. `/-{jsonFileName}`, eg. `/-heros-journey` https://gingknext.vercel.app/-heros-journey)