Although it is possible to [undelete](https://help.github.com/en/github/administering-a-repository/restoring-a-deleted-repository) a Github repository (if you are an onwer).\
You might want to backup your **repo** just in case:\
`git clone https://github.com/repository_name.git`\
\
And to backup the associated **wiki** (if present):\
`git clone https://github.com/repository_name.git.wiki`\
\
Alternatively create a shell **script** to backup all your repos at once.\
In case of the Galaxy repos of Naturalis:\
[Backup_Galaxy_repos.sh](https://github.com/dickgroenenberg/galaxy_notes/blob/master/Files/Backup_Galaxy_repos.sh)