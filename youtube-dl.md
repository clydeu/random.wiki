### Download youtube-dl tool

* [Official download page](https://ytdl-org.github.io/youtube-dl/download.html)
* [Chocolatey package](https://chocolatey.org/packages/youtube-dl)

### Download all videos from a Youtube channel.

`youtube-dl -f best -ciw -o "%(title)s.%(ext)s" -v <channel url>`

### Download Youtube video.

`youtube-dl -f best -i -o "%(title)s.%(ext)s" -v <video url>`