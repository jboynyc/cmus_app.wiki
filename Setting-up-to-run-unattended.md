# Running terminal-free

Initially I was running CMUS on a small netbook (my internal hostname: netbook.local) in an ssh session from my desktop. This was tedious because I had to keep the ssh session open which got in the way of doing other things like restarting my desktop and logging out. I'm now controlling CMUS using the web interface only when I need to. This is done by running cmus and cmus_app as detached processes which I can set up and then ignore.

## From my desktop terminal window:

### start and detach the cmus session
    $ ssh netbook.local
    $ nohup cmus --listen netbook.local &
    ^c
    $ exit

### start and detach the cmus_app
    $ ssh netbook.local
    $ cd /usr/src/cmus_app # if this where you've put the app
    $ nohup python app.py -f config &
    ^c
    $ exit

Now you can hit http://netbook.local:8080 with your browser any time to pause, play, ff etc. and close the page and/or browser when you are done.

It would be great if I could search for artists/albums/songs and control the playlist from the browser as well.