### Prerequisites with depot_tools

    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git

in `fetch_configs/webrtc.py` change _url_ to our repo

    url = 'git@github.com:WeMakedThese/webrtc.git'

commit to local branch (if not gclient sync will throw an error).
Continue getting the code according to [the instruction](https://webrtc.org/native-code/android/)

### Get all branches from chromium

    git clone git@github.com:WeMakedThese/webrtc.git && cd webrtc
    git config --add remote.origin.fetch '+refs/branch-heads/*:refs/remotes/branch-heads/*'
    git fetch

### Versions

Get stable branch from Wikipedia of [Chromium](https://en.wikipedia.org/wiki/Google_Chrome_version_history). For now it's 59.0.3071 

Search for the date. For now it's 2017-06-06

Use commit(at branch) of the same date or nearest. We forked from
    
    branch-heads/59
    commit 38ffd9a17b16c18eb00e2f86f077d64bc14388b9
    Author: deadbeef <deadbeef@webrtc.org>
    Date:   Fri Jun 2 14:51:38 2017 -0700
