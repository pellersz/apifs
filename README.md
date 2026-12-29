## apifs

apifs (a program intended for seniles) is a tool for setting reminders and writing notes.

![apifs logo](./apifs.png)

### Set reminders and notes

Set reminders from the command line. Reminders can be set to go off once, daily (you can customize which days), or with specific time intervals.

For example you can set a reminder to happen on 2025-08-14 9:31:42 with the description "Do your homework" using the command `apifs notify once -w 2025-08-14 9:31:42 --desc Do your homework`.

If you want to be notified at noon on weekdays, you could use `apifs notify daily -w 12:00:00 -d 1-5`, or if you only want to be notified on Mondays and Wednesdays modify the `1-5` from the previous commands to `13`.

For reminders to occure after 2025-11-11 within time intervals of one and a half hours try `apifs notify interval -w 2025-11-11 -i 1h30m`.

To create a note, hit `apifs note -n <note name> --desc <some_description>`.

### How to actually get reminders 

For reminders to actually happen, an apifs server needs to be running. For this `apifs start` will do the trick, and if you want to stop it just ado `apifs stop`

Note: Only one apifs instance can be run by the same user.

### Usage
Synopsis: `apifs <command> [options]`

 ```Commands:
    help            Prints out this message.
    start           Starts the notification server.
    stop            Stops the notification server.
    notify          Used to create notifications. The type of notification can be set with the following specifiers.
        once        A notification which will only notify at a set time and date. This can be set using options.
        daily       Notification which will notify at a set time of day. This and days to notify on can be set using options.
        interval    Notification which will notify in a set time interval from a starting time. These can be set using options.
    note            Used to create a note. To set name and text for the note use options.
    show            By itself it will display all reminders and notes made by apifs. With options, it can display a single reminder or note.
    delete          Used to delete notes and reminders. To specify the note or reminder options must be provided.

Options:
    -w           With noitfy once it specifies the date and time to remind. With notify daily it sets the time of day to remind. With notify interval it sets the date and time for the first notification
    -d           Used to set the days on which a daily notification will happen. The format should be conform [1-7]{1-7} or [1-7]-[1-7] (ex. 325 or 2-5).
    -i           Used to set the duration between notifications with notify interval.
    -s           Used to set sound for notification sound
    -p           Used to set picture for notification
    -n           Used with note to set a name for a note, to show or delete, it specifies that a note is to be shown or deleted, after it the name of the note has to be specified
    -r           To show or delete, it specifies that a reminder is to be shown or deleted, after it the id of the reminder has to be specified
    --desc       Used to set description for notifications and notes. Note that this needs to be the last option, because everything after it will be interpreted as part of --desc
```
