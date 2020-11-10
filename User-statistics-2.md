### User statistics 2
This is an update, though not a replacement, for user_statistics.sh\
If set, user quota will be shown. For some reason this is **not** the case\
with the default quotum set for registered users. That is, the quotum\
is set and active, but unless users are manually added to a named\
quotum in **Quotas** in the **Admin** panel, no association is made between\
the galaxy_user and quota tables (ie. nothing added to user_quota_association).\
\
`sudo -u postgres -H -- psql -d galaxydb -c "SELECT t1.username,t1.email,t3.name,t3.bytes,(t3.bytes/1073741824)GB FROM galaxy_user AS t1 INNER JOIN user_quota_association AS t2 ON t2.user_id = t1.id INNER JOIN quota AS t3 ON t2.quota_id = t3.id ORDER BY t1.username"`