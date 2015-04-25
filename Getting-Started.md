(Incomplete)

* 1  [Downloading an usable release](https://github.com/ucodev/usched/wiki/Getting-Started#downloading-an-usable-release)
* 2  [Deploying uSched](https://github.com/ucodev/usched/wiki/Getting-Started#deploying-usched)
* 3  [Starting uSched](https://github.com/ucodev/usched/wiki/Getting-Started#starting-usched)
* 4  [Performing some initial tests](https://github.com/ucodev/usched/wiki/Getting-Started#performing-some-initial-tests)
* 5  [Playing around with uSched](https://github.com/ucodev/usched/wiki/Getting-Started#playing-around-with-usched)

# Downloading an usable release

Currently, the only usable tree is the v0.1. Download it using [wget](https://www.gnu.org/software/wget/):

    ~$ wget https://github.com/ucodev/usched/archive/v0.1-beta-06.tar.gz

Or via [curl](http://curl.haxx.se/):

    ~$ curl -LO https://github.com/ucodev/usched/archive/v0.1-beta-06.tar.gz

# Deploying uSched

Use the fast track:

    ~$ tar zxvf v0.1-beta-06.tar.gz
    ~$ cd usched-0.1-beta-06
    ~$ su
    Password:
    ~# ./deploy

This will install all the required libraries and uSched binaries

# Starting uSched

You may want to check the [INSTALL.txt](https://github.com/ucodev/usched/blob/master/doc/text/INSTALL.txt) file to install the init scripts for your Operating System, but if you want to start uSched right now, just do the following:

    ~# usched start

# Performing some initial tests

If you want to know if your uSched installation is working, try something simple:

    ~$ usc run 'df >> /tmp/df.out' in 2 seconds then every 5 seconds
    (wait 2 seconds)
    ~$ tail -f /tmp/df.out

If everything is OK, you'll see your partition information being appended to /tmp/df.out every 5 seconds.

# Playing around with uSched

... TODO ...