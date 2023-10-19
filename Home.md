## **Raspberry Pi Image Builder**

### profile.txt
Users can create a profile.txt file, which `make config` will read as your default choices.

* 1) create file
* 2) copy & paste
* 3) add user information

```sh
NAME=""
USERNAME=""
PASSWORD=""
CCACHE="0"
NETWORKMANAGER="1"
RTW88="0"
RTL88XXAU="0"
USERACCT="0"
LOCALE="en_US.UTF-8"
TIMEZONE="America/New_York"
USER_NAMESERVER1="8.8.8.8"
USER_NAMESERVER2="8.8.4.4"
```
* Example (profile.txt)
```sh
NAME="Marvin"
USERNAME="marvin"
PASSWORD="board"
CCACHE="1"
NETWORKMANAGER="0"
RTW88="1"
RTL88XXAU="0"
USERACCT="0"
LOCALE="en_US.UTF-8"
TIMEZONE="America/New_York"
USER_NAMESERVER1="8.8.8.8"
USER_NAMESERVER2="8.8.4.4"
```