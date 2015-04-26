# Introduction

[uSched](http://www.ucodev.org) is a free and [open source](https://www.gnu.org/licenses/gpl-3.0.html) command-line scheduler with an almost-natural language interpreter, delivering remote management and an intuitive programming interface for multiple programming languages. See the [FAQ](https://github.com/ucodev/usched/wiki/FAQ) and the [Getting Started](https://github.com/ucodev/usched/wiki/Getting-Started) guide.

# Table of Contents

* 1  [Introduction](https://github.com/ucodev/usched/wiki#introduction)
* 2  [Table of Contents](https://github.com/ucodev/usched/wiki#table-of-contents)
* 3  [Licensing](https://github.com/ucodev/usched/wiki#licensing)
* 4  [Contributions](https://github.com/ucodev/usched/wiki#contributions)
* 5  [Releases](https://github.com/ucodev/usched/wiki#releases)
 - 5.1 [Current Stable Release](https://github.com/ucodev/usched/wiki#current-stable-release)
 - 5.2 [Next Stable Release](https://github.com/ucodev/usched/wiki#next-stable-release)
 - 5.3 [Current Unstable Stage](https://github.com/ucodev/usched/wiki#current-unstable-stage)
 - 5.4 [Current Development Tree](https://github.com/ucodev/usched/wiki#current-development-tree)
* 6 [Portability](https://github.com/ucodev/usched/wiki#portability)
 - 6.1 [Supported Architectures (tested)](https://github.com/ucodev/usched/wiki#supported-architectures-tested)
 - 6.2 [Supported Operating Systems (tested)](https://github.com/ucodev/usched/wiki#supported-operating-systems-tested)
* 7  [Getting Started](https://github.com/ucodev/usched/wiki#getting-started)
* 8  [Getting Help](https://github.com/ucodev/usched/wiki#getting-help)
* 9  [Bugs](https://github.com/ucodev/usched/wiki#bugs)
* 10 [Reaching the Author](https://github.com/ucodev/usched/wiki#reaching-the-author)

# Licensing
uSched is licensed under the [GNU General Public License version 3](https://www.gnu.org/licenses/quick-guide-gplv3.html).

# Contributions
To contribute to the project, [fork it on GitHub](https://github.com/ucodev/usched/network) and send a pull request with a detailed description of the changes, purpose and improvements made. You may want to check the [Next Development Steps](https://github.com/ucodev/usched/wiki/Next-Development-Steps) page to get a picture of what is needed in the short term.

Before submitting a pull request, have a look into the [Coding Guidelines](https://github.com/ucodev/usched/wiki/Coding-Guidelines) and [Debugging and Unit Testing](https://github.com/ucodev/usched/wiki/Debugging-and-Unit-Testing) wiki page. It contains some basic tests that should be performed and passed before submitting any work to the current tree.

If you want to request a new feature, [follow the request form instructions](https://github.com/ucodev/usched/wiki/Requests).

If you have great ideas that will make sense to be implemented on uSched, but you don't know how to express it in a consolidated feature, just drop us an [email](mailto:bugs@usched.org) with some guidelines and examples of what you're thinking, so we can discuss it further. You can also visit the #usched channel on irc.freenode.org.

# Releases
The following subsections describe the project planning for the next stable releases. For a more detailed description of future releases, see the [Roadmap](https://github.com/ucodev/usched/wiki/Roadmap).

## Current Stable Release
* (no stable releases are available yet)

## Next Stable Release
* [v0.1](https://github.com/ucodev/usched/tree/v0.1) (stable) on 30th April 2015 (expected)

## Current Unstable Stage
* [v0.1-beta-xx](https://github.com/ucodev/usched/tree/v0.1) (Usable for end-users).

## Current Development Tree (master)
* [v0.2-dev-xx](https://github.com/ucodev/usched/wiki/Roadmap#v02) (May not be functional. Developers only.)


# Portability
This section addresses information regarding the currently supported operating systems and architectures.

## Supported Architectures (tested)
* [v0.2-dev-xx](https://github.com/ucodev/usched/wiki/Roadmap#v02):
 - x86/x64
 - ARM
 - SPARC
 - MIPS
 - Alpha
 - SH-4
 - PPC
 - ESA/390

* [v0.1-beta-06](https://github.com/ucodev/usched/releases/tag/v0.1-beta-06) is supported (fully tested) on the following architectures:
 - x86/x64
 - ARM
 - SPARC
 - MIPS
 - Alpha
 - SH-4
 - PPC

The current uSched tree will probably work on other architectures that are not listed here (untested), but there's no way to know until some serious testing is performed. If you have successfully tested uSched on an architecture not listed here, please let us know.

## Supported Operating Systems (tested)
* [v0.2-dev-xx](https://github.com/ucodev/usched/wiki/Roadmap#v02):
 - [Linux](http://www.kernel.org) (kernel >= 3.x.x)
 - [FreeBSD](http://www.freebsd.org) (>= 10.1)
 - [OpenBSD](http://www.openbsd.org) (>= 5.6)
 - [SunOS](http://www.oracle.com/us/products/servers-storage/solaris/solaris10/overview/index.html) (>= 5.10)
 - [Minix](http://www.minix3.org) (>= 3)
 - [Microsoft Windows](http://windows.microsoft.com) (>= 7) [client only]

* [v0.1-beta-06](https://github.com/ucodev/usched/releases/tag/v0.1-beta-06) is supported (fully tested)  on the following operating systems:
 - [Linux](http://www.kernel.org) (kernel >= 3.x.x)
 - [FreeBSD](http://www.freebsd.org) 10.1
 - [OpenBSD](http://www.openbsd.org) (>= 5.6)
 - [SunOS](http://www.oracle.com/us/products/servers-storage/solaris/solaris10/overview/index.html) (>= 5.10)
 - [Microsoft Windows](http://windows.microsoft.com) (>= 7) [client only]

# Getting Started

    ~$ usc run 'wget https://github.com/ucodev/usched/wiki/Getting-Started' now

(Kidding :)... just jump to the [Getting Started](https://github.com/ucodev/usched/wiki/Getting-Started) page)

# Getting Help

If you're an IRC user, go to the **#usched** @ **irc.freenode.net**. Otherwise, ask your question on one of the following websites, depending on the question:

* For questions regarding command-line usage or programming interface:
 - Ask your question on [Stack Overflow](http://stackoverflow.com/), preferably with the tag **usched** if available.

* For questions regarding installation and configuration:
 - Ask your question on [Server Fault](http://serverfault.com/), preferably with the tag **usched** if available.


# Bugs

If you think you've found a bug, you can report it by:

* Opening an [Issue on GitHub](https://github.com/ucodev/usched/issues)
* Sending an email to bugs@usched.org


# Reaching the Author
* Email: pah@ucodev.org
* Twitter: [@phortas](https://twitter.com/phortas)