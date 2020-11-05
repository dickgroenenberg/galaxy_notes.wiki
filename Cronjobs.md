## Issue: virtual env not working in Cron

The **_cleanup_datasets.py_** and **_pgcleanup_datasets.py_** scripts require the galaxy virtual\
environment to be activated (`source /home/galaxy/galaxy/.venv/bin/activate`)\
By default Cron uses /bin/sh which does not support the `source` command. [subject link](https://stackoverflow.com/questions/3287038/cron-and-virtualenv)\
Moreover these scripts make use of hard-coded relative paths and shoud therefore\
be run from `/home/galaxy/galaxy`\
[**Naturalis_cron.sh**](https://github.com/dickgroenenberg/galaxy_notes/blob/master/Files/Naturalis_cron.sh) is a custom shell script in which all cleanup jobs can be set at once.\
\
To run **Naturalis_cron.sh** every night at 3 AM:\
`* 3 * * * /usr/bin/env bash -c 'source /home/galaxy/galaxy/.venv/bin/activate && /home/galaxy/galaxy/cron/Naturalis_cron.sh'`



## cron syntax summary

list active cronjobs\
`crontab -l`\
set or edit current cronjobs\
`crontab -e`\
delete cronjobs\
`crontab -r`\
\
 **M**inute **H**our **D**ay_of_month **M**onth **D**ay_of_week\
` * * * * *`\
cron Test script running every 5 minutes (testing purposes):\
` */5 * * * * /path/to/script/Test.sh`\
cront Test script running 5 minutes past each hour:\
` 5 * * * * /path/to/script/Test.sh`\
\
\