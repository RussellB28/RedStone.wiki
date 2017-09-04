# Configuring RedStone #

RedStone's features can be fully configured by a config file. An example is provided in the `etc` directory. It is recommended you copy the example and create your own config. You can do this as follows:

    cd RedStone/etc && cp example.conf redstone.conf

Using a text editor of your choice, edit the file to your requirements.


## The Server Block ##

The server block is used to configure the networks and servers that RedStone will connected to. It is possible to have multiple server blocks in order to connect to multiple IRC networks. Server blocks always have a name which RedStone uses to identify the network. Server blocks also have the following configurable options:

Option | Valid Values | Description
------------ | ------------- | -------------
host | IPv4/IPv6 address or hostname | This is the address of the IRC server that RedStone will connect to. IPv4 and IPv6 addresses as well as host names are supported here (i.e 93.184.216.34 , 2606:2800:220:1:248:1893:25c8:1946 , irc.example.com)
port | 0-65535 | This is the IRC port that RedStone will connect to. (i.e 6667) **Note: You do not need to prefix SSL ports with a '+'**
nick | Any | This is the nickname that RedStone will use when it connects to the network
ident | Any |This is the ident that RedStone will use when it connects to the network
realname | Any | This is the real name that RedStone will use when it connects to the network
bind | IPv4/IPv6 address | This is the IPv4 or IPv6 bind host that RedStone will use to connect. (if unsure, use 0.0.0.0)
pass | Any | This is the password that is used to connect to password protected servers (not used on most networks)
modes | Characters +, A-Z, a-z | These are the usermodes that RedStone will set on themselves when they connect (i.e +iwx)
ajoin | Valid channel names | This is a list of channels that will be joined on connect. You can have multiple ajoin lines within a server block or alternatively a comma seperated list of channels on one ajoin line (i.e #example,#elpmaxe)
autorejoin | 0 = No & 1 = Yes | This value determines whether RedStone will automatically rejoin a channel when kicked from it.
timeout | Numeric Value | This value determines how long RedStone will try and connect to a server before giving up
ipv6 | 0 = No & 1 = Yes | This value determines if IPv6 is to be used to connect to the server
ssl | 0 = No & 1 = Yes | This values determines if SSL is to be used to connect to the server
verify_ssl | 0 = No & 1 = Yes | This value determines if the SSL certificate will be verified while connecting to the server. **Note: Most networks seem to be using self-signed certificates at present so setting this to '1' may cause issues for some networks**
idstr | Any | This value is the string that RedStone needs to send to identify to IRC Services on a given network. For example if you use '/ns identify password' then the string here needs to be 'ns id password'
sasl_username | Any | This is the account name that you use to identify to IRC Services **Note: RedStone must be compiled with SASL enabled for this to work**
sasl_password | Any | This is the account password that you use to identify to IRC Services **Note: RedStone must be compiled with SASL enabled for this to work**
sasl_timeout | Numeric Value | This is how long RedStone will wait for a response from SASL before giving up **Note: RedStone must be compiled with SASL enabled for this to work**

An example server block is shown below:
```	
    server "AtomicEdge" {
		host "irc.atomicedge.org";
		port 6667;
		nick "SomeBot";
		ident "SomeBot";
		realname "SomeBot";
		bind '0.0.0.0';
		modes "+iwxB";
		ajoin "#somebot,#somechannel";
		ajoin "#someotherchannel";
		autorejoin 1;
		timeout 15;
		ipv6 0;
		ssl 0;
		verify_ssl 0;
		idstr "NS IDENTIFY foobar123";
	}
```


## The Privset Block ##

The Privset block allows you to group multiple command permissions. The privsets can then be assigned to users rather than having to specify a list of command privileges in each users block. Privset blocks normally start with a name which is then used in the user block to assign the privileges to a user. Privset blocks have the following configurable options:

Option | Valid Values | Description
------------ | ------------- | -------------
priv | Command Privilege | This is the privilege name required to run a command
inherit | Privset Name | Inherit the privileges assigned to Privset name into this Privset

**Note: 'ALL' is a valid privilege which enables whoever is assigned it to do anything, including shutdown your bot. Please consider who you assign this value to and whether you trust them!**

An example of a basic Privset block where a user assigned the Privset 'op' can rehash and reload modules within RedStone is shown below:
```    
    privset "op" {
        priv "cmd.rehash";
        priv "cfunc.modules";
    }
```

A more complex example where permissions are inherited is shown below:
```    
    privset "admin" {
        inherit "op";
        priv "cmd.restart";
        priv "cmd.shutdown";
    }
```


## The User Block ##

The user block allows you to assign privileges (set by Privset) to a given user or a channel. User blocks have the following configurable options:

Option | Valid Values | Description
------------ | ------------- | -------------
mask | Full User Mask | This is mask of the user who will gain the privileges. Wildcards are accepted but not overly recommended. (Example Mask: Nick!User@Host) 
net | Network Name | The name of the network that these privileges will apply to
chanstatus | Channel Name | The name of a channel that will receive these privileges. (See notes below)
privs | Privset Name | The name of the Privset that will be assigned to the user or channel

**Note: Chanstatus can be a channel name and/or a channel name with a prefix. For example using 'o:#example' would mean all operators in the channel #example receive the privileges**

An example of a basic user block where a user is granted privileges using the user mask is shown below:
```
user "TrustedUser" {
    mask "Trusty!trustme@example.com";
    privs "admin";
}
```

A more complex example of a user block where all users that are op'd in #example receive privileges is shown below:
```
user "#example" {
    net "Freenode";
    chanstatus "o:#example";
    privs "op";
}
```

## The Alias Block ##

The Alias block allows commands to be aliased under other names. For example 'doafunction" is a long name for a command, this can be aliased to 'daf' using the alias block. Alias blocks have the following configurable options:

Option | Valid Values | Description
------------ | ------------- | -------------
alias | command name & alias | This is the name of the command followed by the alias you wish to use

Alias blocks are relatively easily and simple to use. An example can be found below: 
```
aliases {
    alias "RELOAD REHASH";
    alias "DIE SHUTDOWN";
}
```

## The Database Block ##

The database block is used to setup a back end database for which modules can use to store data. RedStone currently supports the use of SQLLite, MySQL and PostGreSQL. Only one database type can be used. The Database block has the following configurable options:

Option | Valid Values | Description
------------ | ------------- | -------------
format | sqllite, mysql, pgsql | This is the database format that we will use, SQLLite, MySQL or PostGreSQL
filename | Filename | **SQLLite Only** This is the filename that will be used to store the data
name | Database Name | **MySQL/PostGreSQL Only** This is the name of the database that will be used to store the tables of data
host | IPv4/IPv6 address or Hostname | **MySQL/PostGreSQL Only** This is the IPv4/IPv6 address or hostname that will be used to connect to the MySQL or PostGreSQL server
username | Any | **MySQL/PostGreSQL Only** This is the username that will be used when authenticating to the MySQL or PostGreSQL server
password | Any | **MySQL/PostGreSQL Only** This is the password that will be used when authenticating to the MySQL or PostGreSQL server

Database blocks should not be too hard to configure. An example of an SQLLite database block can be found below:
```
database {
    format "sqlite";
}
```

Alternatively MySQL or PostGreSQL can be used. An example of an MySQL database block can be found below:
```
database {
    format "mysql";
    name "mydatabase";
    host "localhost";
    username "myusername";
    password "pa55w0rd";
}
```


## Other Options ##

There are a number of other options that are configurable within RedStone. These have been outlined below:

Option | Valid Values | Description
------------ | ------------- | -------------
loop | poll, select, epoll, ppoll, kqueue | This will change how loops work within RedStone for optimisation purposes
locale | en_US | This currently has no effect (Planned for Future)
logchan | network name/channel name | This will define a channel that the bot will log important debug/developer/error messages to
expire_logs | Numeric Value | This will remove old logs after the number of days specified
contact_home | 0 = No & 1 = Yes | This currently has no effect (Planned for Future)
fantasy_pf | A Character | This will define the prefix used for commands on IRC (i.e '!')
ratelimit | 0 = Off & 1 = On | This will enable or disable rate limiting of commands
ratelimit_time | Seconds | The user will be able to use commands again in this many seconds after being rate limited
ratelimit_amount | Numeric Value | The number of commands the user can execute before the rate limit applies
bantype | 1 - 5 | This will change how the bot bans users (see table below)
module | Module Name | This will load "Module Name" when RedStone starts. One 'module' tag must exist for each module you wish to load


There are currently five ban types that can be used within RedStone. These are as follows:

Option | Type of Ban
------------ | -------------
1 | *!*@hostname
2 | nick!*@*
3 | *!ident@*
4 | nick!*ident@hostname
5 | *!*@*.hostname







