# Accessing YouTube videos with `edbrowse`.

The command line tool `yt-dlp` can download most YouTube videos.
If you have `ffmpeg` installed, `yt-dlp` can use `ffmpeg` to convert the videos to MP3 files, so that you can play them with `mpg123`.

Find the URL for the video that you want to play.
Pass it as an argument to `yt-dlp`:

    $ yt-dlp -x --audio-format mp3 URL

(Replace URL with the URL of the video.)

If the version of `yt-dlp` from your operating system package manager does not download the video,
try installing the latest version from the `yt-dlp` repository:

    $ git clone --depth 1 https://github.com/yt-dlp/yt-dlp
    $ cd yt-dlp
    $ make
    $ sudo make install

Play the MP3 file with `mpg123`.
`mpg123` has nice features like pause, fast forward, rewind,
jump to index 1 through 0, and so on.

Here are some `edbrowse` functions to find, and then download a YouTube video.

    # YouTube search, look for something on YouTube
    function+yts {
        b http://www.youtube.com/results?search_query=~0
    }

If a link looks like what you want, don't go to it, run this
script to download the video.
If the download is successful, you can listen to it, or keep it for your archive.

    #  YouTube extract function.
    function+yte {
        db0
        H-
        ebvar+
        A
        1s/^.*?href=//f
        s/>$//f
        !yt-dlp -x --audio-format mp3 '.
        bw
        ^
    }

    # if you just want to listen to the YouTube video
    function+ytl {
        db0
        H-
        ebvar+
        A
        1s/^.*?href=//f
        s/>$//f
        !mpv --really-quiet '.
        bw
        ^
    }

    #  second link, same as the first
    function+ytl2 {
        db0
        H-
        ebvar+
        A
        4s/^.*?href=//f
        s/>$//f
        !mpv --really-quiet '.
        bw
        ^
    }

If you don't have mpv, or it just doesn't work on a particular video,
put this ytl script in your bin and call it instead of mpv above.
This is not the best approach because it downloads the entire video, then plays it, and in listen mode you don't really need to do that.

    #  YouTube listen script in your PATH
    #  go to your edbrowse temp directory
    cd /tmp/.edbrowse/`id -u`
    #  assumes there are no mp4 files or webm files in this directory!
    # Use either cclive or youtube-dl
    if youtube-dl "$1"
    then
    if [ -f *.mp4 ]
    then
    mpv --really-quiet *.mp4
    rm *.mp4
    fi
    if [ -f *.webm ]
    then
    mpv --really-quiet *.webm
    rm *.webm
    fi
    fi

If you have `edbrowse` 3.6.3 or above, then you don't need any ytl functions or scripts at all.
use the urlmatch feature to establish certain YouTube pages as streams, and play them with mpv.
Your plugin might look like this.

    plugin {
        type = audio/x-pn-realaudio
        desc = streaming audio
        stream
        protocol = rtsp,pnm,sdp,pls
        suffix = rm,ra,ram,ogg,m3u,m3u8,mp4
        urlmatch = youtube.com/watch?|youtube.com/embed/
        content = audio/x-scpls,application/pls+xml
        program = /usr/bin/mpv --really-quiet --load-unsafe-playlists %i
    }