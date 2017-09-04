# Installation Guide (For Linux) #

Before installing RedStone onto a linux server or computer, we ask that you check your system is able to run it. Although the only minimum requirement to run RedStone is that perl is installed, Please also consider the following:
* We cannot guarantee that the official modules shipped with RedStone are not memory intensive despite being tested on a range of operating systems
* We cannot guarantee that the official modules shipped with RedStone are not cpu intensive despite being tested on a range of operating systems
* If you do not have 'root' access to the server or computer you plan to install this on, some modules may fail such as those that rely in XML::Simple as this requires the 'libxml-dev' to be installed

## Recommended Minimum Requirements ##

For those reasons listed above, we recommend that your system has and complies with the following:
* Operating System: Debian 5+, Ubuntu 12.04.5+, CentOS 5+ (Note: This doesn't mean it won't work on other operating systems, but these are the ones with have fully tested)
* Minimum Ram: 512MB (1024MB is recommended if you plan to use more than 3 modules that rely on timers/loops)
* Minimum Diskspace: 2GB (RedStone itself only uses 13mb~ at the time of writing, but we need to take into account the additional cpan modules and logs that will need space)
* Perl Version: v5.10.0 or later
* Git Version: 1.9.1 or later

## How to Install ##

Before we install and to make it easier, It is recommended that you install the require cpan modules to run the base of the bot (i.e without any modules loaded). RedStone currently requires the following modules:
* Class::Unload
* DBI
* DBD::mysql
* DBD::Pg
* DBD::SQLite
* IO::Async
* IO::Async::Stream
* IO::Async::Timer::Periodic
* IO::Socket::IP
* IO::Socket::SSL
* Net::Async::HTTP
* MIME::Base64

To install these modules, run the following command (it may take a while):

    cpan -i Class::Unload DBI DBD::mysql DBD::Pg DBD::SQLite IO::Async IO::Async::Stream IO::Async::Timer::Periodic IO::Socket::IP IO::Socket::SSL Net::Async::HTTP MIME::Base64

Although RedStone may be widely available from other sources, it is recommended that you always obtain the latest version from our repository which we can guarantee to be secure. To obtain the latest version, use the following command:

    git clone https://github.com/RussellB28/RedStone.git

Once this has completed, there will now be a directory named 'RedStone' on your server. Change to the directory using the following command:

    cd RedStone

In this directory is an install script which allows you to install with the following options:

Option | Description
------------ | -------------
--disable-ssl | Disables the ability to use SSL connections (not recommended)
--enable-sasl | Enables SASL to be used to authenticate with networks that support it
--with-mysql | Enables the ability to use MySQL Databases for storage
--enable-sasl | Enables the ability to use PostGreSQL Databases for storage
--sys-wide | Installs files to /bin and /lib as a system program (root required)
--prefix | Installs files to a given directory (i.e --prefix=/home/me/runtime)

Once you have selected your options (if any), append them to the following command:

    ./install

The install script will run and everything should show up as "Found" (because we installed the modules earlier). You will then be asked whether you want to install any official modules and will be asked to enter a comma separated list of these modules. 

Once you have entered these modules, the script will check to ensure that all the required cpan modules to run our module exist. There is a high chance that a few will be returned as "Not Found" as some of our modules rely on cpan modules that we didn't install earlier. To fix this, enter the following command for each not found cpan module:

    cpan -i [module name (i.e XML::Simple)]

When you have installed all the required modules, re-run the install script and ensure that all the modules have now been found. If all has been successful, RedStone is now ready to be configured. Instructions on how to configure RedStone can be found on our [Configuration Page](https://github.com/RussellB28/RedStone/wiki/Configuration)

Once you have finished configuring RedStone, it can be started using the following command:

    ./auto start


# Installation Guide (For Windows) #

Although reported that RedStone works on Windows, we have not personally tested this nor can confirm its compatibility with Windows at this time. We will write up an installation guide once this has been confirmed and tested.