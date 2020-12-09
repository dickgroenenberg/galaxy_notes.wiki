Upon error message:\
perl: warning: Setting locale failed

`locale`\
locale: Cannot set LC_CTYPE to default locale: No such file or directory\
locale: Cannot set LC_ALL to default locale: No such file or directory

Modify **/etc/default/locale** to:\
`LC_CTYPE="en_US.UTF-8"`\
`LC_ALL="en_US.UTF-8"`\
`LANG="en_US.UTF-8"`