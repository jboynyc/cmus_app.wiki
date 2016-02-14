# Running on a small netbook (netbook.local) with only the web interface works like this:

## start and detach the cmus session
    $ ssh netbook.local
    $ nohup cmus --listen netbook.local &
    ^c
    $ exit

## start and detach the cmus_app
    $ ssh netbook.local
    $ cd /usr/src/cmus_app # if this where you've put the app
    $ nohup python app.py -f config &
    ^c
    $ exit

Now you can hit http://netbook.local:8080 with your browser any time to alter the streaming.