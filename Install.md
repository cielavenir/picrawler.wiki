## Install

### Download
* You just need to download the zipball.
* Or optionally you can clone the git repository.
* Anyway the directory structure must be retained.

### Prerequisite
* Of course, you need Ruby **(1.8.7 or 1.9.2+)**.
  * 1.9.1 might work but untested.
* (Although I was a committer) unlike pixpixDownloader (Perl), I won't provide .exe package.

### Windows
* Obtain Win32 Ruby. (1.9.3 is recommended)
  * Maybe MinGW32 is better than MSWin32. MinGW32 version will supersede MSWin32.
  * http://rubyinstaller.org/downloads/ is confirmed to work.
* gem install mechanize #nokogiri (xml parser) has binary package for MinGW32 version.

### OSX
* You can use system Ruby 1.8.7, since picrawler can work with both 1.8.7 and 1.9.2+.
* ARCHFLAGS="-arch x86\_64 -arch i386" gem install nokogiri #important! nokogiri.bundle must have 64bit arch.
* gem install mechanize

Recent RVM 1.9.3-p286 (or later) is stable, so I recommend to install it.

### Debian/Ubuntu
* apt-get install ruby1.9.1
* apt-get install ruby-mechanize #picrawler needs 2.1+

* From 0.10, shebang is changed to #!/usr/bin/env ruby (for compatibility with rvm).
* so on Debian/Ubuntu, you need at least 1.9.3.194-1.
* If you want to launch pcrawl directly,
  * On Debian: update to (current) **wheezy** or use rvm.
  * On Ubuntu: update to **quantal** or use rvm.

```
Fedora might have Ruby 1.9.2+ package.
Anyway I have NO plans to support CentOS (or RedHat), whose Ruby is SADLY still 1.8.5.
```

### Configuration
* Rename Picrawler.ini.sample to Picrawler.ini.
* If Picrawler.ini isn't read properly, you can **put a dummy empty line** to the head...
  * `special thanks to Kikuyama for reporting this.`