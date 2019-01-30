## Conversion drop-off
```sql
select fs1.eventtargettext as "checkout event",
fs2.eventtargettext as "purchase event",
fs1.useremail as "email",
'https://app.fullstory.com/ui/'||'your org id'||'/session/'||fs1.userid||':'||fs1.sessionid as "session replay URL"
from fsexport fs1
left outer join
(select userid, sessionid, eventtargettext
from fsexport
where eventtargettext = 'Purchase') fs2
on fs1.userid = fs2.userid and fs1.sessionid = fs2.sessionid
where "checkout event" = 'Checkout' and "purchase event" is null
```