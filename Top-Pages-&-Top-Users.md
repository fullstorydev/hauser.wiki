## Top pages
You can discover the top pages visited by your users by grouping on `pageurl` and then calculating the average sessions per user for each page.
```sql
select pageurl as "page", 
count(distinct userid) as "unique users", 
count(sessionid) as "total sessions",
"total sessions"/"unique users" as "avg sessions per user"
from fsexport 
group by pageurl
order by "avg sessions per user" desc

```
![image](https://user-images.githubusercontent.com/45576380/51939928-9f124f80-23de-11e9-9b75-945a24adcdd6.png)

## Top users
Grouping on `userid` and counting `distinct sessionid` will provide the number of sessions for each user. You can use this to discover your most active users. Users that have been identified with [FS.indentify()](https://help.fullstory.com/develop-js/identify) will have email addresses.
```sql
select userid as "user id", 
useremail as "email", 
count(distinct sessionid) as "sessions per user",
count(sessionid) as "total events"
from fsexport 
group by userid, useremail
order by "sessions per user" desc
```
<img src="https://user-images.githubusercontent.com/45576380/51942995-68403780-23e6-11e9-8b62-355dff824d8f.png" width=75% />