# Accessing YouTube videos with `edbrowse`.

The command line tool `yt-dlp` can download most YouTube videos.
If you have `ffmpeg` installed, `yt-dlp` can use `ffmpeg` to convert the videos to MP3 files, so that you can play them with `mpg123`.

Find the URL for the video that you want to play.
Pass it as an argument to `yt-dlp`:

    $ yt-dlp -q -x --audio-format mp3 URL

(Replace URL with the URL of the video.)

If the version of `yt-dlp` from your operating system package manager does not download the video,
try installing the latest version from the `yt-dlp` repository:

     $ git clone --depth 1 https://github.com/yt-dlp/yt-dlp
    $ cd yt-dlp
    $ make
    $ sudo make install

You can use a plugin in your edbrowse configuration file to run yt-dlp when you use the `g` command on a YouTube URL:

    plugin {
        type = audio/x-pn-realaudio
        desc = download from YouTube and convert to mp3
    protocol = rtsp,pnm,sdp,pls
        urlmatch = youtube.com/watch?|youtube.com/embed/
        program = yt-dlp -q -x --audio-format mp3 %i
    }