## Introduction
_**whatsapp-play**_ is having many different options for performing different tasks.

```
                 __           
 _      ______  / /___ ___  __
| | /| / / __ \/ / __ `/ / / /
| |/ |/ / /_/ / / /_/ / /_/ / 
|__/|__/ .___/_/\__,_/\__, /  
      /_/            /____/   

usage: wplay [-h] (-wc | -wb | -wti | -wt | -wtb | -pull) NAME

WhatApp-play

positional arguments:
  NAME            contact or group name

optional arguments:
  -h, --help      show this help message and exit
  -wc, --wchat    chatting from command line
  -wb, --wblast   message blast to a person
  -wti, --wtimer  send messages from time to time
  -wt, --wtrack   track online status of person
  -wtb, --wtgbot  sends tracking status to telegram bot
  -pull, --pull   save all chats
```

## Whatsapp Chat
- `wplay -wc "<target_name>"`

Through this command, the user can directly do chatting with their command line.

## Whatsapp Blast
- `wplay -wb "<target_name>"`

Through this command, the user can blast many messages to the target at the same time.

## Whatsapp Track
- `wplay -wt "<target_name>"`

Through this command, the user can track the target person at the current time until the script is terminated. 

**Example**

`$ wplat -wt "abc" #command for tracking`

Then session manager ask for selecting a option. Choose a option according to your need

`? ***Session Manager***:  Continue without saving`

Then it chromium-browser will be open ask to scan the QR code. Scan QR code with your whatsapp app.
```
Looking for: abc
Contacts found:
0: abc
Enter the number of the target you wish to choose: 0 # select the number of target from the above list
You've selected the target named by: abc
Tracking: abc
29/02/2020, 22:14:31 - Status: offline
```

## Whatsapp Telegrambot
- `wplay -wtb "<target_name>"`

Through this command, the user can send the tracking status report to their personal telegram bot.

## Whatsapp Save Chat
- `wplay -pull "Databases/msgstore.db.crypt12"`

Through this command, the user can save all the chats of all persons.

## Whatsapp Message Timer
- `wplay -wti "<target_name>"`

Through this command, the user can send messages to the target person from time to time.