# readergather

The reader page for [Wordgather](https://github.com/HelpComputr) reader sharing.

A writer using Wordgather gives each reader a private link to this page. The link carries, after `#`, which writer's
pages to talk to and that reader's key. Browsers never send the part after `#` to this site, so GitHub only serves the
page itself: no names, keys or writing pass through here. The page talks straight to the writer's own Google Apps
Script (or their own Wordgather server), where the files live.

This repository holds only the built page. It is made from `share/reader.html` in Wordgather.
