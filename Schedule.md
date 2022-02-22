# Schedule

If you want to increase the interval of the check of updates you can simply set the schedule variable.


## Quick-start

Set the interval of git repo checks for changes.

```console
nano .env
```

Run checks every X minutes

```
SCHEDULE_TIME_CHECK="* */X * * * *"
```

## Cron-style Scheduling

```
*    *    *    *    *    *
┬    ┬    ┬    ┬    ┬    ┬
│    │    │    │    │    │
│    │    │    │    │    └ day of week (0 - 7) (0 or 7 is Sun)
│    │    │    │    └───── month (1 - 12)
│    │    │    └────────── day of month (1 - 31)
│    │    └─────────────── hour (0 - 23)
│    └──────────────────── minute (0 - 59)
└───────────────────────── second (0 - 59, OPTIONAL)
```

More informations can be found at [node-schedule](https://github.com/node-schedule/node-schedule#cron-style-scheduling)