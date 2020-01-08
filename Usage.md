## Introduction
_**whatsapp-play**_ is having many different options for performing different tasks.

```
usage: wplay [-h] (-wc | -wb | -wt | -wtb | -pull) NAME

WhatApp-play

positional arguments:
  NAME            contact name of the target

optional arguments:
  -h, --help      show this help message and exit
  -wc, --wchat    chatting from command line
  -wb, --wblast   message blast to a person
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

## Whatsapp Telegrambot
- `wplay -wtb "<target_name>"`

Through this command, the user can sends the tracking status report to their personal telegram bot.

## Whatsapp Save Chat
- `wplay -pull "Databases/msgstore.db.crypt12"`

Through this command, the user can save all the chats of all persons.